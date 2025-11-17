# DreamBoard Migration Documentation

## Executive Summary

This documentation provides a comprehensive guide for migrating the **DreamBoard** project from its current tech stack (FastAPI + Angular) to a new stack using **Django + Next.js**. DreamBoard is an AI-powered video advertisement generation platform that leverages Google Cloud AI services (Gemini, Imagen, Veo) to create professional video content.

## Project Overview

### What is DreamBoard?

DreamBoard is an experimental AI-powered video advertisement generation solution that enables end-to-end video ad creation through:

- **AI-Powered Brainstorming**: Generate story concepts and scene descriptions
- **Multi-Modal Content Generation**: Text, image, and video generation using Google AI
- **Scene-by-Scene Control**: Granular control over each scene's visual and narrative elements
- **Post-Production Editing**: Video merging, transitions, logo/text overlays
- **Brand Consistency**: Integration of brand guidelines throughout the creative process

### Target Migration Stack

| Component | Current | Target |
|-----------|---------|--------|
| **Backend Framework** | FastAPI (Python 3.12+) | Django 4.x/5.x (Python 3.12+) |
| **Frontend Framework** | Angular 20.3 | Next.js 14+ (React) |
| **Backend Server** | Uvicorn (ASGI) | Django + Gunicorn/Uvicorn |
| **Frontend Server** | Node.js/Express Proxy | Next.js API Routes |
| **Database** | Google Cloud Firestore (NoSQL) | PostgreSQL + Django ORM |
| **Authentication** | Google OAuth + Custom | Django OAuth Toolkit + NextAuth.js |
| **API Layer** | FastAPI Routes | Django REST Framework |
| **State Management** | RxJS (Angular Services) | React Context/Redux/Zustand |
| **UI Components** | Angular Material | MUI/Tailwind/Shadcn |
| **Deployment** | Docker + Cloud Run | Docker + Cloud Run (compatible) |

## Core Features to Migrate

### 1. Content Generation Workflow

**Brainstorming Phase**
- Creative brief input and processing
- Brand guidelines upload and parsing
- AI-powered story ideation (Gemini 2.5-flash)
- Scene description generation
- ABCD Framework analysis

**Scene Building Phase**
- Text-to-image generation (Imagen 4)
- Image editing with reference images
- Text-to-video generation (Veo 3)
- Image-to-video generation
- Frame extraction for editing
- Iterative refinement

**Post-Production Phase**
- Video scene merging
- Transition effects (8 types: X_FADE, WIPE, ZOOM, etc.)
- Logo overlay positioning
- Text overlay with customization
- Final video export

### 2. Story Management

- Multi-story project support
- Cloud-based persistence (Firestore → PostgreSQL)
- User-scoped data isolation
- Full CRUD operations
- Auto-save functionality

### 3. File Management

- GCS integration for all media assets
- Upload handling (creative briefs, brand guidelines, reference images)
- Signed URL generation
- Organized storage (by story_id and scene numbers)

### 4. Authentication & Authorization

- Google OAuth 2.0 integration
- Identity-Aware Proxy support
- Service account authentication
- Token-based API access

## Project Statistics

- **Total Backend Files**: 85+ Python files
- **Total Frontend Files**: 57+ TypeScript files
- **Backend Services**: 17 service classes
- **Frontend Components**: 18 Angular components
- **API Endpoints**: 35+ REST endpoints
- **Data Models**: 20+ models (backend + frontend)
- **Lines of Code**: ~15,000+ (estimated)

## Key Technologies & Dependencies

### Backend Core Dependencies
```
fastapi==0.115.11
uvicorn==0.34.0
google-cloud-aiplatform==1.95.1
google-cloud-firestore==2.21.0
google-genai>=1.5.0
moviepy==1.0.3
opencv-python-headless==4.11.0.86
pydantic-settings==2.8.1
```

### Frontend Core Dependencies
```
@angular/core: ^20.3.2
@angular/material: ^20.2.5
@angular/router: ^20.3.2
rxjs: ~7.8.0
typescript: 5.9.2
```

### Google Cloud Services Used
- **AI Platform (Vertex AI)**: Gemini, Imagen, Veo models
- **Cloud Storage**: Media asset storage
- **Firestore**: NoSQL data persistence
- **Cloud Run**: Serverless deployment
- **Cloud Build**: CI/CD pipeline
- **Cloud Logging**: Application logging
- **Artifact Registry**: Container registry

## Migration Complexity Assessment

### Low Complexity (Direct Port)
- ✅ Static file serving
- ✅ Environment configuration
- ✅ Docker containerization
- ✅ GCS integration
- ✅ Basic CRUD operations

### Medium Complexity (Adaptation Required)
- ⚠️ API endpoint structure (FastAPI → DRF)
- ⚠️ Pydantic models → Django models
- ⚠️ Angular components → React components
- ⚠️ RxJS observables → React hooks/state
- ⚠️ Angular routing → Next.js routing

### High Complexity (Significant Rework)
- 🔴 Async video processing workflows
- 🔴 Real-time operation status updates
- 🔴 Complex video editing service (51KB transitions_service.py)
- 🔴 Multi-modal AI service integration
- 🔴 Firestore → PostgreSQL data migration

## Documentation Structure

This migration documentation is organized into the following files:

1. **MIGRATION_OVERVIEW.md** (this file) - Project summary and migration strategy
2. **BACKEND_ARCHITECTURE.md** - Detailed backend architecture and services
3. **FRONTEND_ARCHITECTURE.md** - Frontend components and structure
4. **DATA_MODELS.md** - Complete data model specifications
5. **API_REFERENCE.md** - API endpoint documentation
6. **EXTERNAL_INTEGRATIONS.md** - Google Cloud and AI service integration
7. **DEPLOYMENT_GUIDE.md** - Configuration and deployment procedures
8. **DJANGO_NEXTJS_MIGRATION_GUIDE.md** - Step-by-step migration instructions

## Migration Strategy Recommendations

### Phase 1: Foundation (Weeks 1-2)
1. Set up Django project structure
2. Set up Next.js project with TypeScript
3. Configure PostgreSQL database
4. Port core data models
5. Set up authentication flow

### Phase 2: Backend Core (Weeks 3-5)
1. Implement Django REST Framework APIs
2. Port service layer (GCS, Gemini, Imagen, Veo)
3. Implement async task processing (Celery/Django Q)
4. Migrate Firestore data to PostgreSQL
5. Set up API authentication

### Phase 3: Frontend Core (Weeks 6-8)
1. Build Next.js component structure
2. Port Angular components to React
3. Implement state management
4. Create API integration layer
5. Build routing structure

### Phase 4: Feature Parity (Weeks 9-11)
1. Port all generation workflows
2. Implement post-production features
3. Build story management UI
4. Implement file upload/management
5. Testing and bug fixes

### Phase 5: Polish & Deploy (Weeks 12-13)
1. UI/UX refinement
2. Performance optimization
3. Security audit
4. Documentation
5. Production deployment

## Critical Migration Considerations

### 1. Async Operations
- **Current**: FastAPI native async/await
- **Target**: Django async views + Celery for long-running tasks
- **Challenge**: Video generation can take 30+ seconds

### 2. Real-Time Updates
- **Current**: HTTP polling
- **Target**: WebSocket/Server-Sent Events or continue polling
- **Recommendation**: Consider Django Channels for WebSocket support

### 3. Video Processing
- **Current**: MoviePy + OpenCV in FastAPI service
- **Target**: Same libraries in Django + background task queue
- **Challenge**: 51KB transitions_service.py needs careful porting

### 4. Data Migration
- **Current**: Firestore document structure
- **Target**: Relational PostgreSQL schema
- **Challenge**: Need migration script for existing user data

### 5. State Management
- **Current**: RxJS observables and Angular services
- **Target**: React hooks + Context/Redux
- **Challenge**: Complex inter-component communication

## Success Criteria

The migration will be considered successful when:

1. ✅ All 35+ API endpoints are functional
2. ✅ All 18 UI components are ported and working
3. ✅ Video generation workflow matches current functionality
4. ✅ Post-production features (transitions, overlays) work identically
5. ✅ Authentication and authorization function properly
6. ✅ Performance is equal to or better than current system
7. ✅ All existing stories can be migrated/accessed
8. ✅ UI/UX is visually similar and functionally equivalent

## Next Steps

1. Review all documentation files in this directory
2. Set up development environment for Django + Next.js
3. Create detailed task breakdown for each migration phase
4. Begin Phase 1: Foundation setup
5. Establish testing strategy for validating feature parity

---

**Note**: This is an experimental project by Google LLC. The migration should maintain the experimental nature while improving maintainability and scalability through the Django + Next.js stack.

**License**: Apache 2.0 (same as original project)

**Last Updated**: 2025-11-17
