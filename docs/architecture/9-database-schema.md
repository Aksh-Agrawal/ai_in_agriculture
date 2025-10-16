# 9. Database Schema

PostgreSQL schema optimized for full-text search in Hindi, fast FAQ retrieval, and analytics aggregation.

## Schema Definition

```sql
-- Extensions
CREATE EXTENSION IF NOT EXISTS pg_trgm;
CREATE EXTENSION IF NOT EXISTS "uuid-ossp";

-- Enums
CREATE TYPE category_type AS ENUM ('crops', 'pests', 'weather', 'schemes', 'market', 'equipment');
CREATE TYPE faq_status AS ENUM ('draft', 'published', 'archived');
CREATE TYPE event_type AS ENUM ('page_view', 'search_query', 'faq_view', 'voice_input_used', 'image_upload', 'offline_cache_hit', 'feedback_submitted');

-- FAQ Table
CREATE TABLE faqs (
    id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
    question TEXT NOT NULL,
    answer TEXT NOT NULL,
    category category_type NOT NULL,
    subcategory VARCHAR(100),
    tags TEXT[] DEFAULT '{}',
    source VARCHAR(255) NOT NULL,
    verified_by VARCHAR(255) NOT NULL,
    verified_date DATE NOT NULL,
    language VARCHAR(10) DEFAULT 'hi' NOT NULL,
    status faq_status DEFAULT 'draft' NOT NULL,
    popularity INTEGER DEFAULT 0 NOT NULL,
    average_rating NUMERIC(3, 2) DEFAULT 0.0,
    created_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP,
    search_vector tsvector GENERATED ALWAYS AS (
        to_tsvector('simple', coalesce(question, '') || ' ' || coalesce(answer, '') || ' ' || array_to_string(tags, ' '))
    ) STORED
);

-- Indexes
CREATE INDEX idx_faqs_category ON faqs(category) WHERE status = 'published';
CREATE INDEX idx_faqs_popularity ON faqs(popularity DESC) WHERE status = 'published';
CREATE INDEX idx_faqs_search_vector ON faqs USING GIN(search_vector);
CREATE INDEX idx_faqs_question_trgm ON faqs USING GIN(question gin_trgm_ops);

-- Feedback Table
CREATE TABLE feedback (
    id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
    faq_id UUID NOT NULL REFERENCES faqs(id) ON DELETE CASCADE,
    rating INTEGER NOT NULL CHECK (rating >= 1 AND rating <= 5),
    helpful BOOLEAN,
    comment TEXT,
    session_id VARCHAR(255) NOT NULL,
    device_info TEXT,
    created_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP
);

CREATE INDEX idx_feedback_faq_id ON feedback(faq_id);

-- Image Diagnosis Table
CREATE TABLE image_diagnoses (
    id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
    image_url VARCHAR(500) NOT NULL,
    identified_disease VARCHAR(255) NOT NULL,
    confidence NUMERIC(5, 2) NOT NULL CHECK (confidence >= 0 AND confidence <= 100),
    treatment TEXT,
    session_id VARCHAR(255) NOT NULL,
    crop_type VARCHAR(100),
    is_correct BOOLEAN,
    kindwise_request_id VARCHAR(255),
    created_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP
);

-- Analytics Events Table
CREATE TABLE analytics_events (
    id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
    event_type event_type NOT NULL,
    event_data JSONB DEFAULT '{}'::jsonb,
    session_id VARCHAR(255) NOT NULL,
    timestamp TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP,
    device_info TEXT,
    connection_type VARCHAR(10)
);

CREATE INDEX idx_analytics_event_type ON analytics_events(event_type);
CREATE INDEX idx_analytics_timestamp ON analytics_events(timestamp DESC);

-- Categories Table
CREATE TABLE categories (
    id category_type PRIMARY KEY,
    label_hindi VARCHAR(100) NOT NULL,
    label_english VARCHAR(100) NOT NULL,
    icon_name VARCHAR(50) NOT NULL,
    display_order INTEGER NOT NULL,
    description TEXT
);

-- Treatments Table
CREATE TABLE treatments (
    id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
    disease_name VARCHAR(255) NOT NULL UNIQUE,
    disease_name_hindi VARCHAR(255) NOT NULL,
    description TEXT,
    treatment_steps TEXT NOT NULL,
    organic_options TEXT,
    chemical_options TEXT,
    prevention_tips TEXT,
    source VARCHAR(255),
    verified_by VARCHAR(255),
    created_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP
);

-- Triggers for auto-update timestamps
CREATE OR REPLACE FUNCTION update_updated_at_column()
RETURNS TRIGGER AS $$
BEGIN
    NEW.updated_at = CURRENT_TIMESTAMP;
    RETURN NEW;
END;
$$ LANGUAGE plpgsql;

CREATE TRIGGER update_faqs_updated_at BEFORE UPDATE ON faqs
    FOR EACH ROW EXECUTE FUNCTION update_updated_at_column();

-- Trigger for auto-update FAQ average_rating
CREATE OR REPLACE FUNCTION update_faq_average_rating()
RETURNS TRIGGER AS $$
BEGIN
    UPDATE faqs
    SET average_rating = (
        SELECT ROUND(AVG(rating)::numeric, 2)
        FROM feedback
        WHERE faq_id = COALESCE(NEW.faq_id, OLD.faq_id)
    )
    WHERE id = COALESCE(NEW.faq_id, OLD.faq_id);
    RETURN COALESCE(NEW, OLD);
END;
$$ LANGUAGE plpgsql;

CREATE TRIGGER update_faq_rating_on_feedback_insert
    AFTER INSERT ON feedback
    FOR EACH ROW EXECUTE FUNCTION update_faq_average_rating();

-- Seed Data
INSERT INTO categories (id, label_hindi, label_english, icon_name, display_order, description) VALUES
    ('crops', 'फसलें', 'Crops', 'sprout', 1, 'Crop care, cultivation practices'),
    ('pests', 'कीट और रोग', 'Pests & Diseases', 'bug', 2, 'Pest identification, disease management'),
    ('weather', 'मौसम', 'Weather', 'cloud-rain', 3, 'Seasonal advice, weather patterns'),
    ('schemes', 'सरकारी योजनाएं', 'Government Schemes', 'file-text', 4, 'Agricultural subsidies, insurance'),
    ('market', 'बाज़ार भाव', 'Market Prices', 'trending-up', 5, 'Crop prices, market trends'),
    ('equipment', 'उपकरण', 'Equipment', 'tool', 6, 'Agricultural machinery, tools');

-- Views
CREATE OR REPLACE VIEW popular_faqs_for_cache AS
SELECT id, question, answer, category, subcategory, tags, source, verified_by, verified_date, popularity, average_rating
FROM faqs
WHERE status = 'published'
ORDER BY popularity DESC
LIMIT (SELECT CEIL(COUNT(*) * 0.6) FROM faqs WHERE status = 'published');

-- Functions
CREATE OR REPLACE FUNCTION search_faqs(
    search_query TEXT,
    category_filter category_type DEFAULT NULL,
    result_limit INTEGER DEFAULT 10
)
RETURNS TABLE (
    id UUID,
    question TEXT,
    answer TEXT,
    category category_type,
    subcategory VARCHAR(100),
    relevance_score REAL
) AS $$
BEGIN
    RETURN QUERY
    SELECT
        f.id,
        f.question,
        f.answer,
        f.category,
        f.subcategory,
        ts_rank(f.search_vector, plainto_tsquery('simple', search_query)) +
        (f.popularity::real / 1000) as relevance_score
    FROM faqs f
    WHERE
        f.status = 'published'
        AND (category_filter IS NULL OR f.category = category_filter)
        AND (
            f.search_vector @@ plainto_tsquery('simple', search_query)
            OR f.question % search_query
        )
    ORDER BY relevance_score DESC
    LIMIT result_limit;
END;
$$ LANGUAGE plpgsql;
```

---
