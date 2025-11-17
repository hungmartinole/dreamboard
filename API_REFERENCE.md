# API Reference Documentation

## Base URLs

- **Development**: `http://localhost:8080/api`
- **Production**: `https://your-backend-url.run.app/api`

## Authentication

All API requests (except health checks) require authentication via Google OAuth token.

**Header**:
```
Authorization: Bearer <google_oauth_token>
```

---

## Text Generation API

**Base Path**: `/api/text_generation`

### 1. Brainstorm Stories

Generate multiple story concepts based on creative brief.

**Endpoint**: `POST /brainstorm_stories`

**Request Body**:
```json
{
  "num_stories": 3,
  "creative_brief_idea": "A summer campaign promoting eco-friendly products",
  "target_audience": "Millennials interested in sustainability",
  "brand_guidelines": "Use green color palette, casual tone...",
  "video_format": "YouTube",
  "num_scenes": 5
}
```

**Response**: `200 OK`
```json
[
  {
    "id": "story-uuid-1",
    "title": "Green Summer Revolution",
    "description": "A journey through sustainable living...",
    "brand_guidelines_adherence": "Follows green palette, uses casual friendly tone...",
    "abcd_adherence": "* Attention: Opens with vibrant nature scene...\n* Branding: Logo appears at 2s, product at 5s...\n* Connection: Emotional appeal to environmental consciousness...\n* Direction: Clear CTA to visit website",
    "scenes": [
      {
        "number": 1,
        "description": "Opening scene with lush green forest",
        "brand_guidelines_alignment": "Uses primary green (#2E7D32)",
        "image_prompt": "Lush green forest, golden hour lighting, wide shot, cinematic, vibrant greens and warm sunlight, serene atmosphere"
      }
    ]
  }
]
```

**Django View Example**:
```python
class TextGenerationViewSet(viewsets.ViewSet):
    @action(detail=False, methods=['post'])
    def brainstorm_stories(self, request):
        serializer = StoriesGenerationRequestSerializer(data=request.data)
        serializer.is_valid(raise_exception=True)

        # Async task
        task = brainstorm_stories_task.delay(serializer.validated_data)

        return Response({
            'task_id': task.id,
            'status': 'processing'
        }, status=status.HTTP_202_ACCEPTED)
```

### 2. Brainstorm Scenes

Generate scene descriptions from an idea.

**Endpoint**: `POST /brainstorm_scenes`

**Request Body**:
```json
{
  "idea": "A tech startup founder's journey",
  "brand_guidelines": "Modern, professional, innovative tone",
  "num_scenes": 4
}
```

**Response**: `200 OK`
```json
[
  {
    "number": 1,
    "description": "Founder working late at night in small office",
    "brand_guidelines_alignment": "Professional setting, modern aesthetic",
    "image_prompt": "Young professional working on laptop in modern minimalist office, late evening, soft blue lighting, determined expression"
  }
]
```

### 3. Create Image Prompt from Scene

Convert scene description to optimized image generation prompt.

**Endpoint**: `POST /create_image_prompt_from_scene`

**Request Body**:
```json
{
  "scene_description": "A family enjoying picnic in the park"
}
```

**Response**: `200 OK`
```json
{
  "new_prompt": "Happy family of four having picnic on checkered blanket in sunny park, green grass, trees in background, golden hour lighting, warm atmosphere, candid moment, photorealistic, shallow depth of field",
  "done": true,
  "operation_name": "",
  "execution_message": "success"
}
```

### 4. Enhance Image Prompt

Enhance an existing prompt with brand guidelines and scene context.

**Endpoint**: `POST /enhance_image_prompt`

**Request Body**:
```json
{
  "prompt": "Person drinking coffee",
  "scene_description": "Morning routine scene, peaceful atmosphere",
  "brand_guidelines": "Warm tones, cozy aesthetic, lifestyle brand"
}
```

**Response**: `200 OK`
```json
{
  "new_prompt": "Person in cozy sweater holding warm coffee mug near window, soft morning light streaming in, warm amber and cream tones, peaceful serene atmosphere, lifestyle photography, shallow depth of field, film grain aesthetic",
  "done": true
}
```

### 5. Extract Text from File

Extract text from uploaded PDF/DOCX files (creative brief, brand guidelines).

**Endpoint**: `POST /extract_text_from_file`

**Request Body**:
```json
{
  "file_gcs_uri": "gs://bucket/path/brand-guidelines.pdf",
  "file_type": "application/pdf"
}
```

**Response**: `200 OK`
```json
{
  "extracted_text": "Brand Guidelines\n\nColor Palette:\nPrimary: #2E7D32 (Green)\n...",
  "done": true
}
```

---

## Image Generation API

**Base Path**: `/api/image_generation`

### 1. Generate Images

Generate images for scenes using Imagen API.

**Endpoint**: `POST /generate_image/{story_id}`

**Path Parameters**:
- `story_id`: UUID of the story

**Request Body**:
```json
{
  "scenes": [
    {
      "scene_num": 1,
      "img_prompt": "Lush green forest, golden hour lighting, cinematic",
      "creative_dir": {
        "aspect_ratio": "16:9",
        "model": "imagen-4.0-generate-001",
        "number_of_images": 2,
        "output_mime_type": "image/png",
        "person_generation": "allow_adult",
        "safety_filter_level": "BLOCK_ONLY_HIGH",
        "language": "en",
        "output_compression_quality": 75,
        "negative_prompt": "text, watermark, blurry",
        "enhance_prompt": true,
        "seed": null
      },
      "reference_images": [],
      "use_reference_image_for_image": false
    }
  ]
}
```

**Response**: `200 OK`
```json
[
  {
    "scene_ids": "scene-uuid-1",
    "segment_number": 1,
    "done": true,
    "operation_name": "projects/.../operations/...",
    "execution_message": "success",
    "images": [
      {
        "id": "image-uuid-1",
        "name": "scene_1_image_1.png",
        "gcs_uri": "gs://bucket/story-id/scene_1_image_1.png",
        "signed_uri": "https://storage.googleapis.com/bucket/...",
        "gcs_fuse_path": "/gcs/bucket/story-id/scene_1_image_1.png",
        "mime_type": "image/png"
      },
      {
        "id": "image-uuid-2",
        "name": "scene_1_image_2.png",
        "gcs_uri": "gs://bucket/story-id/scene_1_image_2.png",
        "signed_uri": "https://storage.googleapis.com/bucket/...",
        "gcs_fuse_path": "/gcs/bucket/story-id/scene_1_image_2.png",
        "mime_type": "image/png"
      }
    ]
  }
]
```

### 2. Generate Images with Reference (Image Editing)

Generate/edit images using reference images.

**Request Body** (with reference):
```json
{
  "scenes": [
    {
      "scene_num": 1,
      "img_prompt": "Same scene but in winter with snow",
      "use_reference_image_for_image": true,
      "edit_mode": "EDIT_MODE_INPAINT",
      "reference_images": [
        {
          "name": "reference.png",
          "gcs_uri": "gs://bucket/reference.png",
          "signed_uri": "...",
          "gcs_fuse_path": "...",
          "mime_type": "image/png",
          "reference_id": 1,
          "reference_type": "style",
          "description": "Winter aesthetic reference"
        }
      ]
    }
  ]
}
```

### 3. Upload Image

Upload reference images to GCS.

**Endpoint**: `POST /upload_image`

**Request**: Multipart form data
```
file: <binary_file_data>
story_id: "story-uuid"
```

**Response**: `200 OK`
```json
{
  "name": "reference_image.png",
  "gcs_uri": "gs://bucket/story-id/reference_image.png",
  "signed_uri": "https://storage.googleapis.com/...",
  "gcs_fuse_path": "/gcs/bucket/story-id/reference_image.png",
  "mime_type": "image/png"
}
```

---

## Video Generation API

**Base Path**: `/api/video_generation`

### 1. Generate Videos from Scenes

Generate videos for multiple scenes using Veo API.

**Endpoint**: `POST /generate_videos_from_scenes/{story_id}`

**Request Body**:
```json
{
  "video_segments": [
    {
      "scene_id": "scene-uuid-1",
      "segment_number": 1,
      "prompt": "Camera slowly pans through lush green forest at golden hour",
      "seed_image": {
        "name": "scene_1_image_1.png",
        "gcs_uri": "gs://bucket/story-id/scene_1_image_1.png",
        "signed_uri": "...",
        "gcs_fuse_path": "...",
        "mime_type": "image/png"
      },
      "duration_in_secs": 5,
      "aspect_ratio": "16:9",
      "frames_per_sec": 24,
      "person_generation": "allow_adult",
      "output_resolution": "1080p",
      "sample_count": 1,
      "seed": null,
      "negative_prompt": "",
      "generate_audio": false,
      "enhance_prompt": true,
      "include_video_segment": true,
      "regenerate_video_segment": false
    }
  ]
}
```

**Response**: `200 OK`
```json
[
  {
    "done": true,
    "operation_name": "projects/.../operations/...",
    "execution_message": "success",
    "videos": [
      {
        "id": "video-uuid-1",
        "name": "scene_1_video.mp4",
        "gcs_uri": "gs://bucket/story-id/scene_1_video.mp4",
        "signed_uri": "https://storage.googleapis.com/...",
        "gcs_fuse_path": "/gcs/bucket/story-id/scene_1_video.mp4",
        "mime_type": "video/mp4",
        "duration": 5.0,
        "frames_uris": []
      }
    ],
    "video_segment": {
      "scene_id": "scene-uuid-1",
      "segment_number": 1,
      "prompt": "Camera slowly pans through lush green forest at golden hour"
    }
  }
]
```

### 2. Merge Videos

Merge multiple scene videos with transitions.

**Endpoint**: `POST /merge_videos/{story_id}`

**Request Body**:
```json
{
  "video_segments": [
    {
      "scene_id": "scene-uuid-1",
      "segment_number": 0,
      "selected_video": {
        "id": "video-uuid-1",
        "gcs_uri": "gs://bucket/story-id/scene_1_video.mp4",
        "...": "..."
      },
      "transition": "X_FADE",
      "include_video_segment": true
    },
    {
      "scene_id": "scene-uuid-2",
      "segment_number": 1,
      "selected_video": {
        "id": "video-uuid-2",
        "gcs_uri": "gs://bucket/story-id/scene_2_video.mp4",
        "...": "..."
      },
      "transition": "WIPE",
      "include_video_segment": true
    }
  ]
}
```

**Response**: `200 OK`
```json
{
  "done": true,
  "operation_name": "",
  "execution_message": "success",
  "videos": [
    {
      "id": "final-video-uuid",
      "name": "merged_video.mp4",
      "gcs_uri": "gs://bucket/story-id/merged_video.mp4",
      "signed_uri": "https://storage.googleapis.com/...",
      "gcs_fuse_path": "/gcs/bucket/story-id/merged_video.mp4",
      "mime_type": "video/mp4",
      "duration": 10.0
    }
  ]
}
```

### 3. Apply Logo Overlay

Add logo to video.

**Endpoint**: `POST /apply_logo_overlay/{story_id}`

**Request Body**:
```json
{
  "video_uri": "gs://bucket/story-id/merged_video.mp4",
  "logo_uri": "gs://bucket/logo.png",
  "position": "bottom-right",
  "scale": 0.1,
  "opacity": 0.8
}
```

**Response**: `200 OK`
```json
{
  "video": {
    "id": "final-with-logo-uuid",
    "gcs_uri": "gs://bucket/story-id/final_with_logo.mp4",
    "..."": "..."
  }
}
```

### 4. Apply Text Overlay

Add text overlay to video.

**Endpoint**: `POST /apply_text_overlay/{story_id}`

**Request Body**:
```json
{
  "video_uri": "gs://bucket/story-id/merged_video.mp4",
  "text": "Summer Sale - 50% Off!",
  "position": {"x": 100, "y": 100},
  "font_size": 60,
  "font_color": "white",
  "font_family": "Arial-Bold",
  "duration": 3.0,
  "start_time": 2.0
}
```

### 5. Extract Frames

Extract frames from video at specific timestamps.

**Endpoint**: `POST /extract_frames`

**Request Body**:
```json
{
  "video_uri": "gs://bucket/story-id/scene_1_video.mp4",
  "timestamps": [1.0, 2.5, 4.0]
}
```

**Response**: `200 OK`
```json
{
  "frames": [
    {
      "name": "frame_at_1.0s.png",
      "gcs_uri": "gs://bucket/story-id/frames/frame_1.png",
      "signed_uri": "...",
      "timestamp": 1.0
    }
  ]
}
```

---

## Story Storage API

**Base Path**: `/api/story_storage`

### 1. Read Story

Get a single story by ID.

**Endpoint**: `GET /read_story/{user_id}/{story_id}`

**Response**: `200 OK`
```json
{
  "id": "story-uuid",
  "title": "Summer Campaign",
  "description": "Eco-friendly product promotion",
  "brandGuidelinesAdherence": "...",
  "abcdAdherence": "...",
  "owner": "user@example.com",
  "shareWith": [],
  "scenes": [],
  "generatedVideos": []
}
```

### 2. List All Stories

List all stories for a user.

**Endpoint**: `GET /list_all_stories/{user_id}`

**Response**: `200 OK`
```json
[
  {
    "id": "story-1",
    "title": "Summer Campaign",
    "...": "..."
  },
  {
    "id": "story-2",
    "title": "Winter Launch",
    "...": "..."
  }
]
```

### 3. Save Story

Create or update a story.

**Endpoint**: `POST /save_story/{user_id}`

**Request Body**: Full VideoStory object

**Response**: `200 OK`
```json
{
  "success": true,
  "story_id": "story-uuid"
}
```

### 4. Delete Story

Delete a story.

**Endpoint**: `DELETE /remove_story/{user_id}/{story_id}`

**Response**: `200 OK`
```json
{
  "success": true
}
```

---

## File Upload API

**Base Path**: `/api/file_uploader`

### Upload File

Upload creative brief, brand guidelines, or reference images.

**Endpoint**: `POST /upload_file`

**Request**: Multipart form data
```
file: <binary>
file_type: "creative_brief" | "brand_guidelines" | "reference_image"
```

**Response**: `200 OK`
```json
{
  "name": "brand_guidelines.pdf",
  "gcs_uri": "gs://bucket/uploads/brand_guidelines.pdf",
  "signed_uri": "...",
  "gcs_fuse_path": "...",
  "mime_type": "application/pdf"
}
```

---

## Health Check Endpoints

All service APIs include health check endpoints:

- `GET /api/text_generation/text_health_check`
- `GET /api/image_generation/image_health_check`
- `GET /api/video_generation/video_health_check`
- `GET /api/story_storage/story_health_check`

**Response**: `200 OK`
```json
{
  "status": "ok",
  "service": "text_generation"
}
```

---

## Error Responses

### 400 Bad Request
```json
{
  "error": "Invalid request",
  "detail": "num_stories must be between 1 and 10"
}
```

### 401 Unauthorized
```json
{
  "error": "Unauthorized",
  "detail": "Invalid or missing authentication token"
}
```

### 404 Not Found
```json
{
  "error": "Not found",
  "detail": "Story with id 'xyz' not found"
}
```

### 500 Internal Server Error
```json
{
  "error": "Internal server error",
  "detail": "Failed to generate image: API quota exceeded"
}
```

---

## Rate Limiting

- **Gemini API**: 60 requests/minute (with retry logic)
- **Imagen API**: 30 requests/minute
- **Veo API**: 10 requests/minute
- **File uploads**: 100 MB max file size

---

## Django API Implementation

### URL Configuration

```python
# urls.py
from django.urls import path, include
from rest_framework.routers import DefaultRouter
from api import views

router = DefaultRouter()
router.register(r'text_generation', views.TextGenerationViewSet, basename='text-generation')
router.register(r'image_generation', views.ImageGenerationViewSet, basename='image-generation')
router.register(r'video_generation', views.VideoGenerationViewSet, basename='video-generation')
router.register(r'story_storage', views.StoryStorageViewSet, basename='story-storage')

urlpatterns = [
    path('api/', include(router.urls)),
]
```

### ViewSet Example

```python
# views.py
from rest_framework import viewsets, status
from rest_framework.decorators import action
from rest_framework.response import Response
from .serializers import *
from .tasks import *

class TextGenerationViewSet(viewsets.ViewSet):

    @action(detail=False, methods=['post'])
    def brainstorm_stories(self, request):
        serializer = StoriesGenerationRequestSerializer(data=request.data)
        serializer.is_valid(raise_exception=True)

        # Queue async task
        task = brainstorm_stories_task.delay(
            user_id=request.user.id,
            **serializer.validated_data
        )

        return Response({
            'task_id': task.id,
            'status': 'processing'
        }, status=status.HTTP_202_ACCEPTED)

    @action(detail=False, methods=['get'], url_path='task-status/(?P<task_id>[^/.]+)')
    def task_status(self, request, task_id=None):
        task = AsyncResult(task_id)
        return Response({
            'task_id': task_id,
            'status': task.state,
            'result': task.result if task.ready() else None
        })
```

---

**Next**: See EXTERNAL_INTEGRATIONS.md for Google Cloud service details
