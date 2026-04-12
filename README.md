# AI Assistant for Indian Government Schemes - Design Document

## Design Decisions

To ensure feasibility within hackathon constraints, the system is implemented as a modular monolithic architecture. The architecture is designed for scalability but currently prioritizes clarity, performance, and rapid deployment.

## System Architecture

### High-Level Architecture (Solo MVP)

```
┌─────────────────────────────────────────┐
│         User (Web UI)                   │
│    (React.js - Hindi/English)           │
└─────────────────┬───────────────────────┘
                  │
                  ↓
┌─────────────────────────────────────────┐
│       FastAPI Backend                   │
│  (Python - Single Service)              │
└─────────────────┬───────────────────────┘
                  │
                  ↓
┌─────────────────────────────────────────┐
│  Structured Scheme Filtering            │
│  (Python Logic - Rule-based)            │
└─────────────────┬───────────────────────┘
                  │
                  ↓
┌─────────────────────────────────────────┐
│  LLM (Reasoning + Simplification)       │
│  (OpenAI/Anthropic API)                 │
└─────────────────┬───────────────────────┘
                  │
                  ↓
┌─────────────────────────────────────────┐
│      Formatted Response                 │
│  (JSON → User-friendly text)            │
└─────────────────────────────────────────┘
```

### Future Architecture (Scalable Production)

```
┌─────────────────┐    ┌─────────────────┐    ┌─────────────────┐
│   Mobile App    │    │   Web Portal    │    │  Voice Gateway  │
│   (Android/iOS) │    │   (Responsive)  │    │   (Telephony)   │
└─────────┬───────┘    └─────────┬───────┘    └─────────┬───────┘
          │                      │                      │
          └──────────────────────┼──────────────────────┘
                                 │
                    ┌─────────────┴─────────────┐
                    │     API Gateway           │
                    │   (Load Balancer)         │
                    └─────────────┬─────────────┘
                                  │
          ┌───────────────────────┼───────────────────────┐
          │                       │                       │
┌─────────┴─────────┐   ┌─────────┴─────────┐   ┌─────────┴─────────┐
│   AI Service      │   │  Scheme Service   │   │  User Service     │
│  (NLP/Voice)      │   │  (Discovery)      │   │  (Profile)        │
└─────────┬─────────┘   └─────────┬─────────┘   └─────────┬─────────┘
          │                       │                       │
          │             ┌─────────┴─────────┐             │
          │             │  Integration      │             │
          │             │  Service          │             │
          │             └─────────┬─────────┘             │
          │                       │                       │
          └───────────────────────┼───────────────────────┘
                                  │
                    ┌─────────────┴─────────────┐
                    │     Data Layer            │
                    │  (Cache + Database)       │
                    └───────────────────────────┘
```

### MVP Component Details

#### 1. Web Frontend (React.js)
- Simple, clean interface with large buttons
- Hindi/English language toggle
- Text-based chat interface
- Responsive design for mobile browsers
- No authentication required for MVP

#### 2. FastAPI Backend
- Single Python service handling all requests
- RESTful API endpoints
- Session management (in-memory for MVP)
- LLM API integration
- Scheme filtering logic

#### 3. Scheme Data Layer
- JSON files containing scheme information
- Structured eligibility criteria
- Multi-language content (Hindi/English)
- Easy to update and version control

#### 4. LLM Integration
- OpenAI or Anthropic API
- Prompt engineering for scheme explanations
- Context-aware responses
- Fallback to rule-based responses

### Future Component Details

#### Mobile Application (React Native)
- Cross-platform iOS/Android app
- Offline-first architecture with local caching
- Voice recording and playback capabilities
- Push notification support
- Biometric authentication integration

#### Web Portal (Progressive Web App)
- Responsive design for desktop/mobile browsers
- Service worker for offline functionality
- Web Speech API integration
- Installable PWA for app-like experience

#### Voice Gateway (Telephony)
- IVR system for feature phone users
- Integration with telecom providers
- SMS-based interactions
- USSD code support

#### 2. API Gateway

**Features:**
- Request routing and load balancing
- Rate limiting and throttling
- Authentication and authorization
- Request/response transformation
- Caching layer for frequently accessed data
- API versioning support

**Technology Stack:**
- Kong or AWS API Gateway
- Redis for caching
- JWT for authentication
- SSL/TLS encryption

#### 3. Microservices Architecture

**AI Service**
- Natural Language Processing
- Speech-to-Text conversion
- Text-to-Speech synthesis
- Intent recognition and entity extraction
- Multi-language support

**Scheme Service**
- Scheme discovery and search
- Eligibility calculation
- Application guidance
- Document requirements
- Deadline tracking

**User Service**
- Profile management
- Preference storage
- Authentication
- Notification management
- Usage analytics

**Integration Service**
- Government API integrations
- Third-party service connections
- Data synchronization
- Error handling and retry logic

## Database Design

### MVP Data Structure (JSON-based)

#### Scheme Data Format
```json
{
  "scheme_id": "pm-kisan-2024",
  "scheme_name": {
    "en": "PM-KISAN Samman Nidhi",
    "hi": "पीएम किसान सम्मान निधि"
  },
  "description": {
    "en": "Income support to farmer families",
    "hi": "किसान परिवारों को आय सहायता"
  },
  "category": "agriculture",
  "implementing_ministry": "Ministry of Agriculture",
  "eligibility": {
    "occupation": ["farmer", "agricultural_worker"],
    "land_holding": {"max": 2, "unit": "hectares"},
    "income": {"max": 200000, "unit": "annual"}
  },
  "benefits": {
    "type": "financial",
    "amount": 6000,
    "frequency": "annual",
    "description": {
      "en": "₹6000 per year in three installments",
      "hi": "तीन किस्तों में प्रति वर्ष ₹6000"
    }
  },
  "documents_required": ["aadhaar", "bank_account", "land_records"],
  "application_process": {
    "en": "Apply online at pmkisan.gov.in or visit nearest CSC",
    "hi": "pmkisan.gov.in पर ऑनलाइन आवेदन करें या निकटतम CSC पर जाएं"
  },
  "status": "active"
}
```

### Future Database Schema (PostgreSQL)

```sql
-- Users table
CREATE TABLE users (
    user_id UUID PRIMARY KEY,
    phone_number VARCHAR(15) UNIQUE NOT NULL,
    preferred_language VARCHAR(10) DEFAULT 'hi',
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    last_active TIMESTAMP,
    is_verified BOOLEAN DEFAULT FALSE
);

-- User Demographics
CREATE TABLE user_demographics (
    user_id UUID REFERENCES users(user_id),
    age_group VARCHAR(20),
    gender VARCHAR(10),
    occupation VARCHAR(50),
    income_bracket VARCHAR(20),
    education_level VARCHAR(30),
    family_size INTEGER,
    location_state VARCHAR(50),
    location_district VARCHAR(50),
    location_block VARCHAR(50),
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- User Documents
CREATE TABLE user_documents (
    user_id UUID REFERENCES users(user_id),
    document_type VARCHAR(30), -- aadhaar, pan, bank_account, etc.
    has_document BOOLEAN DEFAULT FALSE,
    document_number VARCHAR(50) ENCRYPTED,
    verified BOOLEAN DEFAULT FALSE,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

### Schemes Database Schema

```sql
-- Government Schemes
CREATE TABLE schemes (
    scheme_id UUID PRIMARY KEY,
    scheme_name VARCHAR(200) NOT NULL,
    scheme_name_local JSONB, -- Multi-language names
    description TEXT,
    description_local JSONB, -- Multi-language descriptions
    category VARCHAR(50),
    subcategory VARCHAR(50),
    implementing_ministry VARCHAR(100),
    scheme_type VARCHAR(30), -- central, state, district
    status VARCHAR(20) DEFAULT 'active',
    launch_date DATE,
    end_date DATE,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- Scheme Eligibility Criteria
CREATE TABLE scheme_eligibility (
    scheme_id UUID REFERENCES schemes(scheme_id),
    criteria_type VARCHAR(30), -- age, income, gender, location, etc.
    criteria_value JSONB, -- Flexible JSON for complex criteria
    is_mandatory BOOLEAN DEFAULT TRUE,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- Scheme Benefits
CREATE TABLE scheme_benefits (
    scheme_id UUID REFERENCES schemes(scheme_id),
    benefit_type VARCHAR(50), -- financial, subsidy, service, etc.
    benefit_amount DECIMAL(12,2),
    benefit_description TEXT,
    benefit_description_local JSONB,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- Required Documents
CREATE TABLE scheme_documents (
    scheme_id UUID REFERENCES schemes(scheme_id),
    document_type VARCHAR(50),
    is_mandatory BOOLEAN DEFAULT TRUE,
    alternatives JSONB, -- Alternative documents
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

### Interaction Logs

```sql
-- User Interactions
CREATE TABLE user_interactions (
    interaction_id UUID PRIMARY KEY,
    user_id UUID REFERENCES users(user_id),
    interaction_type VARCHAR(30), -- voice, text, click
    query_text TEXT,
    query_language VARCHAR(10),
    intent VARCHAR(50),
    entities JSONB,
    response_schemes JSONB, -- Array of recommended scheme IDs
    satisfaction_score INTEGER, -- 1-5 rating
    session_id UUID,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- Application Tracking
CREATE TABLE scheme_applications (
    application_id UUID PRIMARY KEY,
    user_id UUID REFERENCES users(user_id),
    scheme_id UUID REFERENCES schemes(scheme_id),
    application_status VARCHAR(30), -- initiated, in_progress, submitted, approved, rejected
    application_number VARCHAR(50),
    submitted_at TIMESTAMP,
    status_updated_at TIMESTAMP,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

## AI/ML Architecture

### MVP Implementation

#### Simple Eligibility Matching
```python
def check_eligibility(user_profile, scheme):
    """Deterministic rule-based eligibility checking"""
    criteria = scheme['eligibility']
    
    # Check occupation
    if user_profile['occupation'] not in criteria.get('occupation', []):
        return False, "Occupation does not match"
    
    # Check income
    if 'income' in criteria:
        if user_profile['annual_income'] > criteria['income']['max']:
            return False, f"Income exceeds limit of ₹{criteria['income']['max']}"
    
    # Check location
    if 'location' in criteria:
        if user_profile['state'] not in criteria['location']:
            return False, "Scheme not available in your state"
    
    return True, "You are eligible!"

def filter_schemes(user_profile, all_schemes):
    """Filter schemes based on user profile"""
    eligible_schemes = []
    
    for scheme in all_schemes:
        is_eligible, reason = check_eligibility(user_profile, scheme)
        if is_eligible:
            eligible_schemes.append({
                'scheme': scheme,
                'match_score': calculate_relevance(user_profile, scheme)
            })
    
    # Sort by relevance
    return sorted(eligible_schemes, key=lambda x: x['match_score'], reverse=True)
```

#### LLM Integration for Explanations
```python
def generate_explanation(scheme, user_profile, language='hi'):
    """Use LLM to generate user-friendly explanations"""
    
    prompt = f"""
    Explain this government scheme in simple {language} language:
    
    Scheme: {scheme['scheme_name'][language]}
    Benefits: {scheme['benefits']['description'][language]}
    Eligibility: {format_eligibility(scheme['eligibility'], language)}
    
    User Profile:
    - Occupation: {user_profile['occupation']}
    - Location: {user_profile['location']}
    - Income: ₹{user_profile['annual_income']}
    
    Provide:
    1. Simple explanation of the scheme
    2. Why this user is eligible
    3. How to apply
    4. What documents are needed
    
    Keep it conversational and easy to understand.
    """
    
    response = llm_api.generate(prompt)
    return response
```

### Future AI/ML Architecture

#### Natural Language Processing Pipeline

### Future AI/ML Architecture

#### Natural Language Processing Pipeline

```
Voice Input → Speech-to-Text → Language Detection → Intent Classification → Entity Extraction → Response Generation → Text-to-Speech → Voice Output
```

#### Speech Processing
**Speech-to-Text (STT)**
- Google Cloud Speech-to-Text API
- Support for Indian English and regional languages
- Noise reduction and accent adaptation
- Streaming recognition for real-time interaction

**Text-to-Speech (TTS)**
- Google Cloud Text-to-Speech
- Natural-sounding voices in regional languages
- SSML support for pronunciation control
- Adjustable speech rate and pitch

#### 2. Language Processing
**Language Detection**
- Automatic detection of user's language
- Code-mixing support (Hindi-English, etc.)
- Fallback to user's preferred language

**Intent Classification**
```python
# Intent Categories
INTENTS = {
    'scheme_search': ['find schemes', 'योजना खोजें', 'scheme batao'],
    'eligibility_check': ['am I eligible', 'क्या मैं योग्य हूं', 'eligible hai kya'],
    'application_help': ['how to apply', 'कैसे अप्लाई करें', 'apply kaise kare'],
    'document_info': ['documents needed', 'कागजात चाहिए', 'documents kya chahiye'],
    'status_check': ['application status', 'स्थिति जांचें', 'status check karo']
}
```

**Entity Extraction**
- Location entities (state, district, block)
- Demographic entities (age, occupation, income)
- Scheme categories (agriculture, healthcare, education)
- Document types (Aadhaar, PAN, bank account)

#### 3. Recommendation Engine

**Collaborative Filtering**
- User-based recommendations
- Similar user profiles and successful applications
- Regional popularity of schemes

**Content-Based Filtering**
- User profile matching with scheme eligibility
- Category preferences and past interactions
- Seasonal and contextual recommendations

**Hybrid Approach**
```python
def recommend_schemes(user_profile, context):
    # Content-based score
    content_score = calculate_eligibility_match(user_profile, schemes)
    
    # Collaborative score
    collab_score = find_similar_users_preferences(user_profile)
    
    # Contextual score (seasonal, location-based)
    context_score = calculate_contextual_relevance(context, schemes)
    
    # Weighted combination
    final_score = (0.5 * content_score + 
                   0.3 * collab_score + 
                   0.2 * context_score)
    
    return rank_schemes_by_score(final_score)
```

## User Interface Design

### Mobile App Design Principles

#### 1. Voice-First Interface
- Large microphone button prominently displayed
- Visual feedback during voice recording
- Waveform animation during speech
- Clear voice prompts and confirmations

#### 2. Simple Navigation
```
Home Screen:
┌─────────────────────────────────┐
│  🎤  "मुझसे पूछें" (Ask Me)      │  ← Primary CTA
├─────────────────────────────────┤
│  📋  मेरी योजनाएं (My Schemes)   │
│  🔍  योजना खोजें (Find Schemes) │
│  📍  नजदीकी केंद्र (Nearby)      │
│  ⚙️   सेटिंग्स (Settings)       │
└─────────────────────────────────┘
```

#### 3. Accessibility Features
- High contrast mode for visual impairment
- Large text options for elderly users
- Voice navigation for all features
- Haptic feedback for touch interactions

### Conversation Flow Design

#### Voice Interaction Examples

**Scheme Discovery Flow:**
```
User: "मुझे किसान योजना के बारे में बताइए"
Assistant: "आपकी उम्र क्या है और आप कहाँ रहते हैं?"
User: "मैं 45 साल का हूं और उत्तर प्रदेश के बरेली में रहता हूं"
Assistant: "आपके लिए 3 योजनाएं हैं: PM किसान सम्मान निधि, फसल बीमा योजना, और मृदा स्वास्थ्य कार्ड। कौन सी के बारे में जानना चाहते हैं?"
```

**Eligibility Check Flow:**
```
User: "क्या मैं PM आवास योजना के लिए योग्य हूं?"
Assistant: "मुझे कुछ जानकारी चाहिए। आपकी सालाना आय कितनी है?"
User: "2 लाख रुपए"
Assistant: "क्या आपके पास पहले से कोई घर है?"
User: "नहीं"
Assistant: "बहुत अच्छा! आप PM आवास योजना के लिए योग्य हैं। क्या आप आवेदन की प्रक्रिया जानना चाहते हैं?"
```

## Technical Implementation

### Backend Technology Stack

#### MVP Stack
**Backend:**
- Python 3.9+ with FastAPI
- Pydantic for data validation
- LLM API client (OpenAI/Anthropic)

**Data Storage:**
- JSON files for scheme data
- In-memory session storage

**Deployment:**
- Single server or cloud VM
- Docker container
- Nginx for serving frontend

**Frontend:**
- React.js with TypeScript
- Tailwind CSS for styling
- Axios for API calls

#### Future Production Stack

**Programming Languages:**
- Python (FastAPI) for AI services
- Node.js (Express) for API gateway
- Go for high-performance services

**Databases:**
- PostgreSQL for structured data
- Redis for caching and sessions
- Elasticsearch for search functionality

**Message Queue:**
- Apache Kafka for event streaming
- Redis Pub/Sub for real-time notifications

**Monitoring & Logging:**
- Prometheus for metrics
- Grafana for dashboards
- ELK stack for logging

### Frontend Technology Stack

**Mobile App:**
- React Native for cross-platform development
- Redux for state management
- React Native Voice for speech recognition
- AsyncStorage for offline data

**Web Portal:**
- React.js with TypeScript
- Material-UI for consistent design
- Service Workers for offline functionality
- Web Speech API for voice features

### Deployment Architecture

#### MVP Deployment (Single Server)
```
┌─────────────────────────────────┐
│   Cloud VM / Local Server       │
│                                 │
│  ┌──────────────────────────┐  │
│  │   Nginx (Port 80/443)    │  │
│  │   - Serve React build    │  │
│  │   - Reverse proxy to API │  │
│  └──────────┬───────────────┘  │
│             │                   │
│  ┌──────────┴───────────────┐  │
│  │   FastAPI (Port 8000)    │  │
│  │   - API endpoints        │  │
│  │   - LLM integration      │  │
│  │   - Scheme filtering     │  │
│  └──────────┬───────────────┘  │
│             │                   │
│  ┌──────────┴───────────────┐  │
│  │   JSON Files             │  │
│  │   - Scheme data          │  │
│  │   - Config files         │  │
│  └──────────────────────────┘  │
└─────────────────────────────────┘
```

#### Future Cloud Infrastructure (AWS/Azure/GCP)
```
┌─────────────────┐
│   CDN           │ ← Static assets, app downloads
├─────────────────┤
│   Load Balancer │ ← Traffic distribution
├─────────────────┤
│   API Gateway   │ ← Request routing
├─────────────────┤
│   Kubernetes    │ ← Container orchestration
│   Cluster       │
├─────────────────┤
│   Databases     │ ← PostgreSQL, Redis
├─────────────────┤
│   File Storage  │ ← Audio files, documents
└─────────────────┘
```

**Containerization:**
- Docker containers for all services
- Kubernetes for orchestration
- Helm charts for deployment
- CI/CD pipeline with GitLab/GitHub Actions

## Security & Privacy Design

### Data Protection

**Personal Data Handling:**
- Minimal data collection principle
- Local storage for sensitive information
- Encryption at rest and in transit
- Regular data purging policies

**Authentication & Authorization:**
- OTP-based phone verification
- JWT tokens for session management
- Role-based access control
- Biometric authentication option

### Privacy by Design

**Data Minimization:**
```python
# Only collect essential information
user_profile = {
    'age_group': '40-50',  # Instead of exact age
    'location': 'district_level',  # Not exact address
    'income_bracket': 'below_3_lakh',  # Range instead of exact
    'occupation_category': 'agriculture'  # General category
}
```

**Consent Management:**
- Clear consent forms in local languages
- Granular permission controls
- Easy opt-out mechanisms
- Regular consent renewal

## Performance Optimization

### Offline-First Architecture

**Local Data Storage:**
- SQLite for offline scheme data
- Cached voice models for basic recognition
- Progressive sync when online
- Conflict resolution strategies

**Bandwidth Optimization:**
- Compressed API responses
- Image optimization and lazy loading
- Delta sync for data updates
- Adaptive quality for voice/video

### Caching Strategy

**Multi-Level Caching:**
```
Client Cache (Mobile) → CDN → API Gateway Cache → Database Cache
```

**Cache Invalidation:**
- Time-based expiry for scheme data
- Event-driven invalidation for updates
- User-specific cache management
- Graceful degradation on cache miss

## Integration Design

### Government API Integration

**API Standardization:**
```python
class GovernmentAPIAdapter:
    def __init__(self, api_config):
        self.base_url = api_config['base_url']
        self.auth_token = api_config['auth_token']
        self.rate_limit = api_config['rate_limit']
    
    def get_schemes(self, filters):
        # Standardized interface for different govt APIs
        return self.make_request('/schemes', filters)
    
    def check_eligibility(self, user_profile, scheme_id):
        # Common eligibility checking interface
        return self.make_request('/eligibility', {
            'profile': user_profile,
            'scheme': scheme_id
        })
```

**Error Handling:**
- Retry mechanisms for failed requests
- Fallback to cached data
- Graceful degradation of features
- User-friendly error messages

### Third-Party Integrations

**Payment Gateway:**
- Integration with government payment systems
- Support for UPI, net banking, cards
- Transaction tracking and receipts
- Refund and dispute handling

**Document Verification:**
- DigiLocker integration for document access
- Aadhaar authentication for identity verification
- Bank account verification through NPCI
- Educational certificate verification

## Testing Strategy

### Automated Testing

**Unit Tests:**
- 90%+ code coverage for critical components
- Mock external API dependencies
- Test multilingual functionality
- Voice processing pipeline testing

**Integration Tests:**
- End-to-end user journey testing
- API integration testing
- Database transaction testing
- Cross-platform compatibility testing

**Performance Tests:**
- Load testing for concurrent users
- Voice processing latency testing
- Offline functionality testing
- Network failure simulation

### User Acceptance Testing

**Field Testing:**
- Beta testing in rural communities
- Usability testing with elderly users
- Voice recognition accuracy testing
- Regional language testing

**Accessibility Testing:**
- Screen reader compatibility
- Voice-only navigation testing
- High contrast mode testing
- Motor impairment simulation

## Deployment & DevOps

### CI/CD Pipeline

```yaml
# Example GitHub Actions workflow
name: Deploy AI Assistant
on:
  push:
    branches: [main]

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v2
      - name: Run tests
        run: |
          npm test
          python -m pytest
          
  build:
    needs: test
    runs-on: ubuntu-latest
    steps:
      - name: Build Docker images
        run: docker build -t ai-assistant:${{ github.sha }} .
        
  deploy:
    needs: build
    runs-on: ubuntu-latest
    steps:
      - name: Deploy to Kubernetes
        run: kubectl apply -f k8s/
```

### Monitoring & Alerting

**Key Metrics:**
- API response times
- Voice recognition accuracy
- User satisfaction scores
- System availability
- Error rates by component

**Alerting Rules:**
- API response time > 5 seconds
- Voice recognition accuracy < 85%
- System availability < 99.5%
- Error rate > 1%
- Database connection failures

This design provides a comprehensive foundation for building an AI assistant that serves Indian citizens effectively, with special focus on accessibility, multilingual support, and offline capabilities for rural users.

## MVP vs Future: Key Differences

### MVP (Hackathon-Ready)
- **Architecture**: Modular monolith (single FastAPI service)
- **Data**: JSON files with structured scheme data
- **Eligibility**: Deterministic rule-based filtering
- **AI**: LLM for explanations and simplification only
- **Interface**: Web-based text chat
- **Languages**: Hindi and English
- **Deployment**: Single server/VM with Docker
- **Timeline**: 2-3 days for core functionality

### Future (Production-Scale)
- **Architecture**: Microservices with API Gateway
- **Data**: PostgreSQL + OpenSearch vector database
- **Eligibility**: ML-powered matching with semantic search
- **AI**: Full NLP pipeline with voice recognition
- **Interface**: Mobile apps + voice + web + telephony
- **Languages**: 10+ Indian languages with dialects
- **Deployment**: AWS Lambda + Bedrock + CloudFront
- **Timeline**: 6-12 months for full implementation

The MVP approach ensures rapid development while maintaining a clear path to scale. The modular design allows individual components to be upgraded independently as the system matures.
