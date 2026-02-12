# Design Document: RoadSnap

## Overview

RoadSnap is a serverless pothole reporting and prioritization system built on AWS infrastructure. The system follows a three-tier architecture with a React-based frontend, serverless API backend using AWS Lambda and API Gateway, and managed data storage using DynamoDB and S3. The core innovation lies in AI-powered image classification and intelligent duplicate detection using geospatial algorithms.

The system processes user-submitted pothole reports through an automated pipeline: image upload triggers AI analysis for pothole detection and severity scoring, followed by geospatial duplicate detection using the Haversine formula. Reports within 20 meters of existing incidents are merged, while new incidents are created for isolated reports. An administrative dashboard provides comprehensive incident management with sorting, mapping, and prioritization capabilities.

## Architecture

### High-Level Architecture

```mermaid
graph TB
    subgraph "Frontend Layer"
        UI[React Web App]
        Admin[Admin Dashboard]
    end
    
    subgraph "API Layer"
        AGW[API Gateway]
        Auth[Cognito Auth]
    end
    
    subgraph "Compute Layer"
        L1[Submit Report Lambda]
        L2[Process Image Lambda]
        L3[Duplicate Detection Lambda]
        L4[Admin API Lambda]
    end
    
    subgraph "AI/ML Layer"
        BR[Amazon Bedrock]
        RK[Rekognition Fallback]
    end
    
    subgraph "Storage Layer"
        S3[S3 Image Storage]
        DB[DynamoDB Tables]
    end
    
    UI --> AGW
    Admin --> AGW
    AGW --> Auth
    AGW --> L1
    AGW --> L4
    L1 --> L2
    L2 --> BR
    L2 --> RK
    L2 --> L3
    L1 --> S3
    L3 --> DB
    L4 --> DB
    L2 --> DB
```

### Serverless Architecture Benefits

The serverless approach provides automatic scaling, pay-per-use pricing, and reduced operational overhead. API Gateway handles request routing and throttling, while Lambda functions process business logic with automatic scaling. This architecture can handle traffic spikes during emergency situations or viral social media campaigns without manual intervention.

## Components and Interfaces

### Frontend Components

**Report Submission Interface**
- Mobile-responsive form with image upload capability
- GPS coordinate capture with fallback to manual entry
- Real-time validation and progress indicators
- Offline capability with local storage queue

**Admin Dashboard Interface**
- Incident list with sortable columns (severity, report count, date)
- Interactive map view using Leaflet or Mapbox
- "Top 10 Worst Potholes" widget with severity metrics
- Detailed incident view with all associated reports

### Backend API Endpoints

**Public Endpoints**
- `POST /api/reports` - Submit new pothole report
- `GET /api/reports/{id}` - Retrieve report status

**Admin Endpoints (Authenticated)**
- `GET /api/admin/incidents` - List all incidents with pagination
- `GET /api/admin/incidents/{id}` - Get detailed incident information
- `GET /api/admin/dashboard/stats` - Dashboard statistics
- `GET /api/admin/incidents/map` - Map data for visualization

### Lambda Function Architecture

**Submit Report Lambda**
- Validates incoming report data
- Uploads image to S3 with metadata
- Triggers asynchronous image processing
- Returns immediate response to user

**Process Image Lambda**
- Invokes Amazon Bedrock for image analysis
- Falls back to Rekognition for custom object detection
- Extracts pothole classification and severity score
- Triggers duplicate detection process

**Duplicate Detection Lambda**
- Queries existing incidents within geographic bounds
- Calculates Haversine distances to nearby incidents
- Merges reports or creates new incidents
- Updates incident severity and report counts

**Admin API Lambda**
- Handles all administrative queries
- Implements pagination and filtering
- Aggregates statistics for dashboard
- Formats data for map visualization

## Data Models

### DynamoDB Table Design

**Reports Table**
```
Primary Key: report_id (String)
Attributes:
- incident_id (String, GSI)
- user_session_id (String)
- image_s3_key (String)
- latitude (Number)
- longitude (Number)
- timestamp (String, ISO 8601)
- ai_classification (Map)
  - is_pothole (Boolean)
  - severity_score (Number, 1-5)
  - confidence_score (Number, 0-1)
- status (String: pending|processed|rejected)
- metadata (Map)
```

**Incidents Table**
```
Primary Key: incident_id (String)
Attributes:
- latitude (Number)
- longitude (Number)
- severity_score (Number, 1-5)
- report_count (Number)
- first_reported (String, ISO 8601)
- last_updated (String, ISO 8601)
- status (String: active|resolved|duplicate)
- geohash (String, for spatial queries)
```

**Global Secondary Indexes**
- GSI1: severity_score (DESC) + report_count (DESC) for dashboard sorting
- GSI2: geohash for efficient spatial queries
- GSI3: incident_id on Reports table for incident-based queries

### S3 Storage Structure

```
roadsnap-images/
├── reports/
│   ├── {year}/{month}/{day}/
│   │   └── {report_id}.{extension}
└── thumbnails/
    ├── {year}/{month}/{day}/
    │   └── {report_id}_thumb.jpg
```

### AI Classification Response Model

```json
{
  "is_pothole": true,
  "severity_score": 4,
  "confidence_score": 0.87,
  "analysis_details": {
    "detected_features": ["crack", "depression", "debris"],
    "size_estimate": "medium",
    "surface_condition": "asphalt"
  },
  "processing_time_ms": 1250
}
```

## Correctness Properties

*A property is a characteristic or behavior that should hold true across all valid executions of a system—essentially, a formal statement about what the system should do. Properties serve as the bridge between human-readable specifications and machine-verifiable correctness guarantees.*

### Property 1: Report Submission Validation
*For any* submitted report data, the system should accept it if and only if it contains all required fields (image, coordinates or manual location) with valid formats and sizes, and reject it with appropriate error messages otherwise.
**Validates: Requirements 1.2, 1.4, 7.1, 7.2**

### Property 2: AI Classification Completeness
*For any* uploaded image, the AI classifier should return a complete classification result containing pothole detection status, severity score (1-5 if pothole detected), and confidence score (0-1), or properly handle and log analysis failures.
**Validates: Requirements 2.1, 2.2, 2.3, 2.4, 2.5**

### Property 3: Haversine Distance Accuracy
*For any* two GPS coordinate pairs, the calculated Haversine distance should be mathematically correct and consistent with the spherical Earth model.
**Validates: Requirements 3.1**

### Property 4: Duplicate Detection Logic
*For any* new report, if existing incidents exist within 20 meters (calculated via Haversine distance), the report should be attached to the closest incident with updated severity and report count; otherwise, a new incident should be created.
**Validates: Requirements 3.2, 3.3, 3.4, 3.5**

### Property 5: Data Storage Integrity
*For any* successfully processed report, all data (image in S3, metadata in DynamoDB) should be stored with proper referential integrity, appropriate access controls, and consistent retrieval.
**Validates: Requirements 4.1, 4.2, 4.3, 4.5**

### Property 6: Dashboard Sorting Accuracy
*For any* set of incidents, the dashboard should display them correctly sorted by severity score (descending) then by report count (descending), and the "Top 10 worst potholes" should reflect the highest-priority incidents.
**Validates: Requirements 5.1, 5.3**

### Property 7: API Request Routing
*For any* valid API request, API Gateway should route it to the correct Lambda function and return appropriate responses, with proper error handling for invalid requests.
**Validates: Requirements 6.2, 6.5**

### Property 8: Authentication and Authorization
*For any* admin API request, the system should require valid authentication and proper authorization before allowing access to administrative functions.
**Validates: Requirements 7.3**

### Property 9: Rate Limiting Protection
*For any* sequence of API calls from the same source, the system should enforce rate limits to prevent abuse while allowing legitimate usage patterns.
**Validates: Requirements 7.5**

### Property 10: Error Handling and Logging
*For any* error condition in any system component, the system should log detailed error information for debugging while displaying user-friendly error messages that don't expose sensitive information.
**Validates: Requirements 8.1, 8.4, 8.5**

### Property 11: Graceful Degradation
*For any* critical system failure, the system should implement fallback mechanisms to maintain basic functionality (e.g., Rekognition fallback when Bedrock fails, manual review when AI fails).
**Validates: Requirements 8.2**

## Error Handling

### Error Categories and Responses

**Client Errors (4xx)**
- Invalid file format/size: Return 400 with specific validation errors
- Missing required fields: Return 400 with field-specific error messages
- Authentication failures: Return 401 with generic authentication error
- Authorization failures: Return 403 with access denied message

**Server Errors (5xx)**
- AI service failures: Return 503 with retry-after header, trigger manual review queue
- Database connection issues: Return 503 with exponential backoff retry logic
- S3 upload failures: Return 503 with automatic retry mechanism
- Lambda timeout: Return 504 with request tracking for later processing

### Fallback Mechanisms

**AI Classification Fallback**
1. Primary: Amazon Bedrock with Claude/Titan models
2. Secondary: Amazon Rekognition with custom pothole detection model
3. Tertiary: Manual review queue for human classification

**Storage Fallback**
1. Primary: Direct DynamoDB writes with S3 uploads
2. Secondary: SQS dead letter queue for failed operations
3. Tertiary: CloudWatch logs for audit trail and recovery

**Geographic Service Fallback**
1. Primary: Browser geolocation API
2. Secondary: IP-based location estimation
3. Tertiary: Manual address entry with geocoding

## Testing Strategy

### Dual Testing Approach

The system requires both unit testing and property-based testing for comprehensive coverage:

**Unit Tests** focus on:
- Specific examples of valid and invalid inputs
- Edge cases like boundary coordinates (poles, date line)
- Integration points between AWS services
- Error conditions and fallback scenarios

**Property-Based Tests** focus on:
- Universal properties that hold for all inputs
- Comprehensive input coverage through randomization
- Mathematical correctness (Haversine calculations)
- Data integrity across all operations

### Property-Based Testing Configuration

**Framework Selection**: Use `fast-check` for JavaScript/TypeScript or `hypothesis` for Python implementations.

**Test Configuration**:
- Minimum 100 iterations per property test
- Each property test references its design document property
- Tag format: **Feature: roadsnap, Property {number}: {property_text}**

**Example Property Test Structure**:
```javascript
// Feature: roadsnap, Property 3: Haversine Distance Accuracy
fc.assert(fc.property(
  fc.float(-90, 90), fc.float(-180, 180), // lat1, lon1
  fc.float(-90, 90), fc.float(-180, 180), // lat2, lon2
  (lat1, lon1, lat2, lon2) => {
    const distance = calculateHaversineDistance(lat1, lon1, lat2, lon2);
    return distance >= 0 && distance <= 20037.5; // Max possible distance on Earth
  }
));
```

### Integration Testing Strategy

**API Integration Tests**:
- End-to-end report submission workflow
- Admin dashboard data retrieval
- Authentication and authorization flows

**AWS Service Integration Tests**:
- S3 upload and retrieval operations
- DynamoDB read/write operations with GSI queries
- Lambda function invocation and response handling

**Performance Testing**:
- Load testing with concurrent report submissions
- Database query performance with large datasets
- Image processing latency under various conditions

The testing strategy ensures both correctness (through property-based tests) and reliability (through comprehensive unit and integration tests), providing confidence in the system's behavior across all scenarios.