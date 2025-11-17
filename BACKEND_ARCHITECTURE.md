# Backend Architecture Documentation

## Overview

The DreamBoard backend is built with **FastAPI** and follows a **service-oriented architecture** pattern with clear separation of concerns across API routes, business logic, and data models.

## Architecture Pattern

```
┌─────────────────────────────────────────────────────────────┐
│                        FastAPI Application                   │
│                         (main.py)                            │
└─────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────┐
│                      API Router Layer                        │
│                    (api/router.py)                          │
│  ┌────────────┬────────────┬───────────┬─────────────────┐ │
│  │Text Routes │Image Routes│Video Routes│Story Routes     │ │
│  └────────────┴────────────┴───────────┴─────────────────┘ │
└─────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────┐
│                      Service Layer                           │
│  ┌──────────────┬─────────────┬──────────────────────────┐ │
│  │Text Generator│Image Gen    │Video Generator           │ │
│  ├──────────────┼─────────────┼──────────────────────────┤ │
│  │Gemini Service│Image Service│Veo Service               │ │
│  ├──────────────┼─────────────┼──────────────────────────┤ │
│  │Storage Service│Story Service│Editing/Transitions      │ │
│  └──────────────┴─────────────┴──────────────────────────┘ │
└─────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────┐
│                   External Services                          │
│  ┌──────────┬──────────┬──────────┬────────────────────┐   │
│  │Gemini AI │Imagen API│Veo API   │Cloud Storage       │   │
│  │(Vertex)  │(Vertex)  │(Vertex)  │Firestore           │   │
│  └──────────┴──────────┴──────────┴────────────────────┘   │
└─────────────────────────────────────────────────────────────┘
```

## Directory Structure

```
backend/
├── app/
│   ├── main.py                          # Application entry point
│   ├── api/                             # API routing layer
│   │   ├── router.py                    # Main router consolidation
│   │   ├── endpoints/                   # API endpoint definitions
│   │   │   ├── text_gen_routes.py       # Text generation endpoints
│   │   │   ├── image_gen_routes.py      # Image generation endpoints
│   │   │   ├── video_gen_routes.py      # Video generation endpoints
│   │   │   ├── story_routes.py          # Story CRUD endpoints
│   │   │   ├── file_uploader_routes.py  # File upload endpoints
│   │   │   ├── agent_router.py          # Optional: Agent endpoints
│   │   │   ├── scenario_router.py       # Optional: Scenario endpoints
│   │   │   └── login_router.py          # Optional: Login endpoints
│   │   └── admin/                       # Admin CRUD operations
│   │       ├── agents_crud.py
│   │       ├── scenarios_crud.py
│   │       └── subagent_links_crud.py
│   ├── core/                            # Core configuration
│   │   └── config.py                    # Pydantic settings
│   ├── models/                          # Pydantic models
│   │   ├── request_models.py            # Shared request models
│   │   ├── text/
│   │   │   ├── text_gen_models.py
│   │   │   └── text_request_models.py
│   │   ├── image/
│   │   │   ├── image_gen_models.py
│   │   │   └── image_request_models.py
│   │   └── video/
│   │       ├── video_gen_models.py
│   │       └── video_request_models.py
│   ├── services/                        # Business logic layer
│   │   ├── text/
│   │   │   └── text_generator.py        # Text generation orchestrator
│   │   ├── image/
│   │   │   ├── image_generator.py       # Image generation orchestrator
│   │   │   └── image_api_service.py     # Imagen API wrapper
│   │   ├── video/
│   │   │   ├── video_generator.py       # Video generation orchestrator
│   │   │   ├── veo_api_service.py       # Veo API wrapper
│   │   │   ├── editing_service.py       # Video editing operations
│   │   │   ├── transitions_service.py   # Transition effects (51KB!)
│   │   │   ├── logo_service.py          # Logo overlay service
│   │   │   ├── text_service.py          # Text overlay service
│   │   │   └── frame_extractor_service.py # Frame extraction
│   │   ├── gemini_service.py            # Gemini LLM wrapper
│   │   ├── storage_service.py           # GCS operations
│   │   └── story_service.py             # Firestore story persistence
│   ├── prompts/                         # Prompt templates
│   │   ├── text_prompts_library.py      # Text generation prompts
│   │   └── image_prompt_library.py      # Image generation prompts
│   ├── dependencies/                    # Dependency injection
│   │   └── database.py
│   └── orm/                             # Optional: Database schemas
│       ├── sample_data.py
│       └── *.yaml                       # Agent/scenario configs
├── Dockerfile
├── requirements.txt
├── pyproject.toml
└── deploy_backend.sh
```

## Core Services

### 1. GeminiService (gemini_service.py)

**Purpose**: Wrapper for Google Gemini LLM interactions

**Key Features**:
- Multi-modal support (TEXT, DOCUMENT)
- Configurable generation parameters
- Response schema validation
- Retry logic for rate limiting (3 retries with exponential backoff)
- Support for system instructions

**Configuration**:
```python
@dataclass
class LLMParameters:
    model_name: str = "gemini-2.5-flash"
    location: str = os.getenv("LOCATION")
    modality: dict = {"type": "TEXT"}
    response_modalities: dict = {"type": "TEXT"}
    system_instructions: str = ""
    generation_config: dict = {
        "max_output_tokens": 65535,
        "temperature": 1,
        "top_p": 0.95,
        "response_schema": {"type": "string"}
    }
```

**Methods**:
- `execute_gemini_with_genai(prompt, llm_params)` - Execute Gemini with Google GenAI library
- `execute_gemini_with_vertexai(prompt, llm_params)` - Execute Gemini with Vertex AI SDK
- Error handling for `ResourceExhausted` exceptions

**Django Migration Notes**:
- Can be ported as-is, no Django-specific changes needed
- Consider making it a Django service class
- Integrate with Django logging

### 2. StorageService (storage_service.py)

**Purpose**: Google Cloud Storage operations

**Configuration**:
```python
storage_project: str = os.getenv("PROJECT_ID")
bucket_name: str = os.getenv("GCS_BUCKET")
storage_folder_name: str | None = "image_folder/"
```

**Methods**:
- `save_image_to_folder(blob_name, image_data, mime_type)` - Upload images
- `get_blob(uri)` - Get blob from GCS URI
- `download_file(uri)` - Download file as base64
- `upload_file_to_gcs(file_name, file_data, content_type)` - Generic upload
- `generate_signed_url(blob_name, expiration_minutes)` - Create signed URLs
- `upload_bytes_to_gcs(bytes_data, destination_blob_name, content_type)` - Upload from bytes

**Django Migration Notes**:
- Use Django's storage backends framework
- Consider `django-storages[google]` package
- Integrate with Django file upload handling

### 3. StoryService (story_service.py)

**Purpose**: Firestore-based story persistence

**Methods**:
- `save_story(user_id, story_id, story_data)` - Save/update story
- `get_story(user_id, story_id)` - Retrieve single story
- `list_stories(user_id)` - List all user stories
- `delete_story(user_id, story_id)` - Delete story

**Data Structure**:
```python
# Firestore path: users/{user_id}/stories/{story_id}
{
    "id": str,
    "title": str,
    "description": str,
    "owner": str,
    "shareWith": list[str],
    "scenes": list[VideoScene],
    "generatedVideos": list[Video]
}
```

**Django Migration Notes**:
- Replace with Django ORM models
- Use PostgreSQL instead of Firestore
- Create migration scripts for existing data
- Consider user relationships and permissions

### 4. TextGenerator (services/text/text_generator.py)

**Purpose**: Orchestrate all text generation tasks using Gemini

**Key Methods**:
```python
def brainstorm_stories(
    creative_brief_idea: str,
    target_audience: str,
    brand_guidelines: str,
    video_format: str,
    num_stories: int,
    num_scenes: int
) -> list[StoryItem]

def brainstorm_scenes(
    idea: str,
    brand_guidelines: str,
    num_scenes: int
) -> list[SceneItem]

def create_image_prompt_from_scene(scene_description: str) -> str

def create_video_prompt_from_scene(scene_description: str) -> str

def enhance_image_prompt(
    prompt: str,
    scene_description: str,
    brand_guidelines: str
) -> str

def extract_text_from_file(file_gcs_uri: str, file_type: str) -> str
```

**Prompt Templates Used**:
- `STORIES.SYSTEM_INSTRUCTIONS` - Creative director system prompt
- `STORIES.CREATE_STORIES` - Story brainstorming template
- `STORIES.CREATE_STORIES_WITH_BRAND_GUIDELINES` - Brand-aware story creation
- `SCENES.CREATE_SCENES` - Scene generation template
- `IMAGE_PROMPT.ENHANCE_PROMPT` - Image prompt enhancement
- `VIDEO_PROMPT.ENHANCE_PROMPT` - Video prompt enhancement

**Django Migration Notes**:
- Port as Django service class
- Consider Celery task for long-running operations
- Use Django signals for progress updates

### 5. ImageGenerator (services/image/image_generator.py)

**Purpose**: Orchestrate image generation workflow

**Key Methods**:
```python
def generate_images_from_scenes(
    story_id: str,
    scenes: list[Scene]
) -> list[ImageGenerationResponse]
```

**Process Flow**:
1. Validate scene configuration
2. Build Imagen API request
3. Call ImageService for generation
4. Upload images to GCS
5. Generate signed URLs
6. Return response with image URIs

**Supported Features**:
- Text-to-image generation
- Image editing with reference images
- Batch generation (multiple images per scene)
- Reference image types: RAW, MASK, SUBJECT, STYLE, CONTROLLED

**Django Migration Notes**:
- Port as Django service
- Use Django file handling for uploads
- Consider async processing for generation

### 6. ImageService (services/image/image_api_service.py)

**Purpose**: Direct Imagen API wrapper

**Key Methods**:
```python
def generate_images(
    prompt: str,
    creative_direction: CreativeDirection,
    reference_images: list[ImageReference] = None
) -> list[Image]

def edit_image(
    prompt: str,
    reference_images: list[ImageReference],
    creative_direction: CreativeDirection
) -> list[Image]
```

**Imagen API Configuration**:
```python
# Model: imagen-4.0-generate-001
# Parameters:
- aspect_ratio: "1:1", "16:9", "9:16", "4:3", "3:4"
- number_of_images: 1-8
- output_mime_type: "image/png", "image/jpeg"
- person_generation: "allow_adult", "block_all"
- safety_filter_level: BLOCK_ONLY_HIGH, BLOCK_MEDIUM_AND_ABOVE
- enhance_prompt: bool
- seed: int (for reproducibility)
- negative_prompt: str
```

**Django Migration Notes**:
- No changes needed for API calls
- Integrate with Django settings for configuration

### 7. VideoGenerator (services/video/video_generator.py)

**Purpose**: Main video generation orchestrator

**Key Methods**:
```python
def generate_videos_from_scenes(
    story_id: str,
    video_segments: list[VideoSegmentRequest]
) -> list[VideoGenerationResponse]

def merge_videos(
    story_id: str,
    video_segments: list[VideoSegmentRequest],
    output_file_name: str
) -> VideoGenerationResponse
```

**Process Flow**:
1. Validate video segment configuration
2. Call VeoAPIService for generation
3. Store videos in GCS
4. Apply post-processing (if requested)
5. Return response with video URIs

**Django Migration Notes**:
- Use Celery for async video generation
- Implement progress tracking
- Consider Django Channels for real-time updates

### 8. VeoAPIService (services/video/veo_api_service.py)

**Purpose**: Veo API wrapper for video generation

**Key Methods**:
```python
def generate_video(
    prompt: str,
    seed_image: Image = None,
    duration_secs: int = 5,
    aspect_ratio: str = "16:9"
) -> Video
```

**Veo API Configuration**:
```python
# Model: veo-003
# Parameters:
- duration_in_secs: 5-8 seconds
- aspect_ratio: "16:9", "9:16", "1:1"
- frames_per_sec: 24, 30
- person_generation: "allow_adult", "block_all"
- output_resolution: "720p", "1080p"
- sample_count: 1-4
- enhance_prompt: bool
- generate_audio: bool
```

**Generation Modes**:
- Text-to-video (prompt only)
- Image-to-video (seed_image + prompt)

**Django Migration Notes**:
- No changes to API calls
- Integrate with Django async tasks

### 9. TransitionsService (services/video/transitions_service.py)

**Purpose**: Apply transition effects between video scenes

**File Size**: 51KB - Most complex service

**Supported Transitions**:
1. **X_FADE** - Cross-fade dissolve
2. **WIPE** - Directional wipe
3. **ZOOM** - Zoom in/out transition
4. **ZOOM_WARP** - Warped zoom effect
5. **DIP_TO_BLACK** - Fade to black then fade in
6. **CONCATENATE** - Direct concatenation
7. **BLUR** - Blur transition
8. **SLIDE** - Slide transition
9. **SLIDE_WARP** - Warped slide effect

**Dependencies**:
- MoviePy 1.0.3
- OpenCV 4.11.0.86
- NumPy
- SciPy

**Key Method**:
```python
def apply_transitions(
    video_clips: list[VideoFileClip],
    transition_type: Transition,
    transition_duration: float = 1.0
) -> VideoFileClip
```

**Django Migration Notes**:
- Port carefully - complex video processing logic
- Ensure all dependencies are installed
- Use Celery for background processing
- Test each transition type thoroughly

### 10. LogoService (services/video/logo_service.py)

**Purpose**: Apply logo overlays to videos

**Key Methods**:
```python
def apply_logo(
    video_path: str,
    logo_path: str,
    position: str = "bottom-right",
    scale: float = 0.1
) -> str
```

**Supported Positions**:
- "top-left", "top-right"
- "bottom-left", "bottom-right"
- "center"

**Django Migration Notes**:
- Port as Django service
- Handle logo uploads via Django file storage

### 11. TextService (services/video/text_service.py)

**Purpose**: Apply text overlays to videos

**Key Methods**:
```python
def apply_text_overlay(
    video_path: str,
    text: str,
    position: tuple = (50, 50),
    font_size: int = 50,
    color: str = "white",
    duration: float = None
) -> str
```

**Django Migration Notes**:
- Port as Django service
- Consider font file management

### 12. FrameExtractorService (services/video/frame_extractor_service.py)

**Purpose**: Extract frames from videos for editing

**Key Methods**:
```python
def extract_frame_at_timestamp(
    video_uri: str,
    timestamp_seconds: float
) -> Image

def extract_frames_at_intervals(
    video_uri: str,
    interval_seconds: float
) -> list[Image]
```

**Django Migration Notes**:
- Port as Django service
- Handle temporary file storage

## API Endpoints

### Text Generation Endpoints

**Base Path**: `/api/text_generation`

| Method | Endpoint | Purpose | Request Body | Response |
|--------|----------|---------|--------------|----------|
| POST | `/brainstorm_stories` | Generate story ideas | `StoriesGenerationRequest` | `list[StoryItem]` |
| POST | `/brainstorm_scenes` | Generate scene descriptions | `ScenesGenerationRequest` | `list[SceneItem]` |
| POST | `/create_image_prompt_from_scene` | Convert scene to image prompt | `SceneDescription` | `str` |
| POST | `/create_video_prompt_from_scene` | Convert scene to video prompt | `SceneDescription` | `str` |
| POST | `/enhance_image_prompt` | Improve image prompt | `PromptEnhanceRequest` | `str` |
| POST | `/enhance_video_prompt` | Improve video prompt | `PromptEnhanceRequest` | `str` |
| POST | `/extract_text_from_file` | Extract from PDF/DOC | `ExtractTextRequest` | `str` |
| GET | `/text_health_check` | Health check | - | `{"status": "ok"}` |

### Image Generation Endpoints

**Base Path**: `/api/image_generation`

| Method | Endpoint | Purpose | Request Body | Response |
|--------|----------|---------|--------------|----------|
| POST | `/generate_image/{story_id}` | Generate images for scenes | `ImageGenerationRequest` | `list[ImageGenerationResponse]` |
| POST | `/download_image` | Download image from GCS | `ImageDownloadRequest` | Base64 image |
| POST | `/upload_image` | Upload image to GCS | File upload | `UploadedFile` |
| GET | `/image_health_check` | Health check | - | `{"status": "ok"}` |

### Video Generation Endpoints

**Base Path**: `/api/video_generation`

| Method | Endpoint | Purpose | Request Body | Response |
|--------|----------|---------|--------------|----------|
| POST | `/generate_videos_from_scenes/{story_id}` | Generate videos | `VideoGenerationRequest` | `list[VideoGenerationResponse]` |
| POST | `/merge_videos/{story_id}` | Merge scene videos | `VideoMergeRequest` | `VideoGenerationResponse` |
| POST | `/apply_text_overlay/{story_id}` | Add text overlays | `TextOverlayRequest` | `VideoGenerationResponse` |
| POST | `/apply_logo_overlay/{story_id}` | Add logo overlays | `LogoOverlayRequest` | `VideoGenerationResponse` |
| POST | `/extract_frames` | Extract frames from video | `FrameExtractionRequest` | `list[Image]` |
| POST | `/get_default_video_prompt` | Get default template | - | `str` |
| GET | `/video_health_check` | Health check | - | `{"status": "ok"}` |

### Story Storage Endpoints

**Base Path**: `/api/story_storage`

| Method | Endpoint | Purpose | Request Body | Response |
|--------|----------|---------|--------------|----------|
| GET | `/read_story/{user_id}/{story_id}` | Get single story | - | `VideoStory` |
| GET | `/list_all_stories/{user_id}` | List all user stories | - | `list[VideoStory]` |
| POST | `/save_story/{user_id}` | Save/update story | `VideoStory` | `{"success": true}` |
| DELETE | `/remove_story/{user_id}/{story_id}` | Delete story | - | `{"success": true}` |
| GET | `/story_health_check` | Health check | - | `{"status": "ok"}` |

### File Upload Endpoints

**Base Path**: `/api/file_uploader`

| Method | Endpoint | Purpose | Request Body | Response |
|--------|----------|---------|--------------|----------|
| POST | `/upload_file` | Upload files to GCS | Multipart form data | `UploadedFile` |

## Configuration (core/config.py)

```python
from pydantic_settings import BaseSettings

class Settings(BaseSettings):
    # Application
    APP_NAME: str = "DreamBoard"
    ENV: str = "dev"  # dev | prod

    # Google Cloud
    PROJECT_ID: str
    LOCATION: str = "us-central1"
    GCS_BUCKET: str
    FIRESTORE_DB: str = "dreamboard-db"

    # API Configuration
    API_PREFIX: str = "/api"
    CORS_ORIGINS: list[str] = ["*"]

    # Authentication
    USE_AUTH_MIDDLEWARE: bool = False

    # Optional Features
    USE_AGENTS: bool = False

    # User Agent
    USER_AGENT: str = "dreamboard/1.0"

    class Config:
        env_file = ".env"
        case_sensitive = True
```

## Main Application (main.py)

```python
from fastapi import FastAPI
from fastapi.middleware.cors import CORSMiddleware
from core.config import settings
from api.router import router

app = FastAPI(
    title="DreamBoard API",
    description="AI-powered video advertisement generation",
    version="1.0.0"
)

# CORS middleware
app.add_middleware(
    CORSMiddleware,
    allow_origins=settings.CORS_ORIGINS,
    allow_credentials=True,
    allow_methods=["*"],
    allow_headers=["*"],
)

# Include API router
app.include_router(router, prefix=settings.API_PREFIX)

# Optional: Authentication middleware
if settings.USE_AUTH_MIDDLEWARE:
    app.add_middleware(AuthMiddleware)

# Optional: Agent initialization
if settings.USE_AGENTS:
    initialize_agent_system()
```

## Django Migration Strategy

### 1. Project Structure

```
dreamboard_backend/
├── dreamboard/                 # Django project
│   ├── settings.py
│   ├── urls.py
│   ├── wsgi.py
│   └── asgi.py
├── api/                        # Django app for API
│   ├── views/                  # DRF ViewSets
│   ├── serializers/            # DRF Serializers
│   ├── models.py               # Django models
│   └── urls.py
├── services/                   # Service layer (port from FastAPI)
│   ├── text/
│   ├── image/
│   ├── video/
│   ├── gemini_service.py
│   ├── storage_service.py
│   └── story_service.py
├── prompts/                    # Prompt templates (same)
├── tasks.py                    # Celery tasks
├── requirements.txt
└── Dockerfile
```

### 2. Key Packages

```txt
Django==5.0
djangorestframework==3.14.0
django-cors-headers==4.3.1
django-storages[google]==1.14
psycopg2-binary==2.9.9
celery==5.3.4
redis==5.0.1
google-cloud-aiplatform==1.95.1
google-cloud-storage==2.21.0
moviepy==1.0.3
opencv-python-headless==4.11.0.86
```

### 3. Model Migration Example

**FastAPI Pydantic Model**:
```python
class Scene(BaseModel):
    scene_num: int
    img_prompt: str
    image_uri: Optional[List[str]] = []
    creative_dir: Optional[CreativeDirection] = None
```

**Django Model**:
```python
from django.db import models

class Scene(models.Model):
    story = models.ForeignKey('Story', on_delete=models.CASCADE, related_name='scenes')
    scene_num = models.IntegerField()
    img_prompt = models.TextField()
    image_uri = models.JSONField(default=list)
    creative_dir = models.JSONField(null=True, blank=True)

    class Meta:
        ordering = ['scene_num']
        unique_together = ['story', 'scene_num']
```

### 4. API View Migration Example

**FastAPI Endpoint**:
```python
@router.post("/brainstorm_stories")
async def brainstorm_stories(request: StoriesGenerationRequest):
    text_generator = TextGenerator(project_id, location)
    stories = text_generator.brainstorm_stories(...)
    return stories
```

**Django REST Framework ViewSet**:
```python
from rest_framework import viewsets
from rest_framework.decorators import action
from rest_framework.response import Response

class TextGenerationViewSet(viewsets.ViewSet):

    @action(detail=False, methods=['post'])
    def brainstorm_stories(self, request):
        serializer = StoriesGenerationSerializer(data=request.data)
        serializer.is_valid(raise_exception=True)

        # Use Celery for async processing
        task = brainstorm_stories_task.delay(serializer.validated_data)

        return Response({
            'task_id': task.id,
            'status': 'processing'
        })
```

### 5. Async Processing with Celery

```python
# tasks.py
from celery import shared_task

@shared_task
def brainstorm_stories_task(params):
    text_generator = TextGenerator(
        settings.PROJECT_ID,
        settings.LOCATION
    )
    stories = text_generator.brainstorm_stories(**params)
    return stories
```

## Testing Strategy

1. **Unit Tests**: Test each service method
2. **Integration Tests**: Test API endpoints
3. **Video Processing Tests**: Test transitions and overlays
4. **AI Service Tests**: Mock Gemini/Imagen/Veo calls
5. **Performance Tests**: Test long-running operations

## Performance Considerations

- **Video Generation**: 20-60 seconds per scene
- **Image Generation**: 5-15 seconds per image
- **Text Generation**: 2-10 seconds
- **Video Merging**: Depends on scene count and transitions
- **Frame Extraction**: 1-5 seconds

## Security Considerations

1. Validate all file uploads
2. Sanitize user inputs for prompts
3. Use signed URLs for GCS access
4. Implement rate limiting
5. Validate video/image file types
6. Limit file sizes
7. Use service account authentication for GCP

---

**Next**: See FRONTEND_ARCHITECTURE.md for frontend details
