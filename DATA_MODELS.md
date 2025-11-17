# Data Models Documentation

## Overview

This document provides comprehensive specifications for all data models used in DreamBoard, including both backend (Python/Pydantic) and frontend (TypeScript) models, along with Django migration equivalents.

---

## Core Domain Models

### 1. Story Model

The Story model represents a complete video advertisement project with all its scenes and generated content.

#### TypeScript (Frontend)

```typescript
export interface Story {
  id: string;
  title: string;
  description: string;
  brandGuidelinesAdherence: string;
  abcdAdherence: string;
  scenes: Scene[];
}

export interface VideoStory {
  id: string;
  title: string;
  description: string;
  brandGuidelinesAdherence: string;
  abcdAdherence: string;
  scenes: VideoScene[];
  generatedVideos: Video[];
  owner: string;
  shareWith: string[];
}
```

#### Django Model Equivalent

```python
from django.db import models
from django.contrib.auth import get_user_model

User = get_user_model()

class Story(models.Model):
    id = models.UUIDField(primary_key=True, default=uuid.uuid4)
    title = models.CharField(max_length=255)
    description = models.TextField()
    brand_guidelines_adherence = models.TextField()
    abcd_adherence = models.TextField()
    owner = models.ForeignKey(User, on_delete=models.CASCADE, related_name='stories')
    share_with = models.ManyToManyField(User, related_name='shared_stories', blank=True)
    created_at = models.DateTimeField(auto_now_add=True)
    updated_at = models.DateTimeField(auto_now=True)

    class Meta:
        verbose_name_plural = 'Stories'
        ordering = ['-updated_at']

    def __str__(self):
        return self.title
```

#### Firestore Structure (Current)

```
users/{user_id}/stories/{story_id}
{
  "id": "story-uuid",
  "title": "Summer Campaign",
  "description": "A summer promotional video",
  "brandGuidelinesAdherence": "Follows brand color palette...",
  "abcdAdherence": "Attention: Opens with...",
  "scenes": [...],
  "generatedVideos": [...],
  "owner": "user@example.com",
  "shareWith": ["user2@example.com"]
}
```

---

### 2. Scene Model

Represents a single scene within a story, including both image and video generation settings.

#### TypeScript (Frontend)

```typescript
export interface Scene {
  id: string;
  number: number;
  description: string;
  imagePrompt: string;
}

export interface VideoScene {
  id: string;
  number: number;
  description: string;
  imageGenerationSettings: ImageGenerationSettings;
  videoGenerationSettings: VideoGenerationSettings;
}
```

#### Python (Backend)

```python
from pydantic import BaseModel
from typing import Optional, List

class Scene(BaseModel):
    scene_num: int
    img_prompt: str
    image_uri: Optional[List[str]] = []
    image_content_type: Optional[str] = "image/png"
    scene_id: Optional[List[str]] = []
    creative_dir: Optional[CreativeDirection] = None
    video_prompt: Optional[str] = ""
    reference_images: Optional[List[ImageReference]] = None
    use_reference_image_for_image: Optional[bool] = False
    edit_mode: Optional[str] = "EDIT_MODE_DEFAULT"
    scene_type: Optional[int] = 1  # 1: IMAGE, 2: VIDEO
```

#### Django Model Equivalent

```python
class Scene(models.Model):
    SCENE_TYPE_CHOICES = [
        (1, 'Image'),
        (2, 'Video'),
    ]

    id = models.UUIDField(primary_key=True, default=uuid.uuid4)
    story = models.ForeignKey(Story, on_delete=models.CASCADE, related_name='scenes')
    number = models.IntegerField()
    description = models.TextField()
    image_prompt = models.TextField()
    video_prompt = models.TextField(blank=True)
    scene_type = models.IntegerField(choices=SCENE_TYPE_CHOICES, default=1)

    # JSON fields for complex nested data
    image_uri = models.JSONField(default=list)
    scene_ids = models.JSONField(default=list)
    creative_direction = models.JSONField(null=True, blank=True)
    reference_images = models.JSONField(null=True, blank=True)

    # Settings flags
    use_reference_image_for_image = models.BooleanField(default=False)
    edit_mode = models.CharField(max_length=50, default='EDIT_MODE_DEFAULT')

    class Meta:
        ordering = ['number']
        unique_together = ['story', 'number']

    def __str__(self):
        return f"Scene {self.number} - {self.story.title}"
```

---

### 3. Image Models

#### Image (Basic)

```typescript
// TypeScript
export interface Image {
  id: string;
  name: string;
  gcsUri: string;
  signedUri: string;
  gcsFusePath: string;
  mimeType: string;
}
```

```python
# Python (dataclass)
@dataclass
class Image:
    name: str
    gcs_uri: str
    mime_type: str
    signed_uri: str
    gcs_fuse_path: str
    image_bytes: Optional[bytes] = None
```

```python
# Django Model
class Image(models.Model):
    id = models.UUIDField(primary_key=True, default=uuid.uuid4)
    scene = models.ForeignKey(Scene, on_delete=models.CASCADE, related_name='images')
    name = models.CharField(max_length=255)
    gcs_uri = models.URLField(max_length=500)
    signed_uri = models.URLField(max_length=1000)
    gcs_fuse_path = models.CharField(max_length=500)
    mime_type = models.CharField(max_length=50)
    created_at = models.DateTimeField(auto_now_add=True)

    def __str__(self):
        return self.name
```

#### ImageReference (Extended)

```typescript
// TypeScript
export interface ImageReference extends Image {
  referenceId?: number;
  referenceType: string;        // RAW, MASK, SUBJECT, STYLE, CONTROLLED
  referenceSubType: string;     // Person, Animal, etc.
  description?: string;
  maskMode?: string;
  maskDilation?: number;
  segmentationClasses?: number[];
  enableControlImageComputation?: boolean;
}
```

```python
# Python (dataclass)
class IMAGE_REFERENCE_TYPES(enum.Enum):
    RAW = "raw"
    MASK = "mask"
    SUBJECT = "subject"
    STYLE = "style"
    CONTROLLED = "controlled"

@dataclass
class ImageReference(Image):
    reference_id: Optional[int] = None
    reference_type: Optional[str] = None
    reference_subtype: Optional[str] = None
    description: Optional[str] = None
    mask_mode: Optional[str] = None
    mask_dilation: Optional[float] = None
    segmentation_classes: Optional[List[int]] = None
    enable_control_image_computation: bool = False
```

```python
# Django Model
class ImageReference(models.Model):
    REFERENCE_TYPE_CHOICES = [
        ('raw', 'Raw'),
        ('mask', 'Mask'),
        ('subject', 'Subject'),
        ('style', 'Style'),
        ('controlled', 'Controlled'),
    ]

    image = models.OneToOneField(Image, on_delete=models.CASCADE, related_name='reference_data')
    reference_id = models.IntegerField(null=True, blank=True)
    reference_type = models.CharField(max_length=20, choices=REFERENCE_TYPE_CHOICES)
    reference_subtype = models.CharField(max_length=50, blank=True)
    description = models.TextField(blank=True)

    # Mask-specific fields
    mask_mode = models.CharField(max_length=50, blank=True)
    mask_dilation = models.FloatField(null=True, blank=True)
    segmentation_classes = models.JSONField(null=True, blank=True)

    # Control-specific fields
    enable_control_image_computation = models.BooleanField(default=False)

    def __str__(self):
        return f"{self.reference_type} - {self.image.name}"
```

#### ImageGenerationSettings

```typescript
// TypeScript
export interface ImageGenerationSettings {
  prompt: string;
  numImages: number;
  aspectRatio?: string;
  outputMimeType?: string;
  compressionQuality?: number;
  language?: string;
  safetyFilterLevel?: string;
  personGeneration?: string;
  seed?: number;
  negativePrompt?: string;
  selectedImageForVideo?: Image;
  referenceImages?: ImageReference[];
  generatedImages: Image[];
  useReferenceImageForImage?: boolean;
  editMode?: string;
}
```

```python
# Django Model
class ImageGenerationSettings(models.Model):
    ASPECT_RATIO_CHOICES = [
        ('1:1', '1:1 Square'),
        ('16:9', '16:9 Landscape'),
        ('9:16', '9:16 Portrait'),
        ('4:3', '4:3 Standard'),
        ('3:4', '3:4 Portrait'),
    ]

    scene = models.OneToOneField(Scene, on_delete=models.CASCADE, related_name='image_settings')
    prompt = models.TextField()
    num_images = models.IntegerField(default=1)
    aspect_ratio = models.CharField(max_length=10, choices=ASPECT_RATIO_CHOICES, default='1:1')
    output_mime_type = models.CharField(max_length=20, default='image/png')
    compression_quality = models.IntegerField(default=75)
    language = models.CharField(max_length=10, default='en')
    safety_filter_level = models.CharField(max_length=50, default='BLOCK_ONLY_HIGH')
    person_generation = models.CharField(max_length=20, default='allow_adult')
    seed = models.IntegerField(null=True, blank=True)
    negative_prompt = models.TextField(blank=True)
    use_reference_image = models.BooleanField(default=False)
    edit_mode = models.CharField(max_length=50, default='EDIT_MODE_DEFAULT')
    selected_image_for_video = models.ForeignKey(
        Image,
        on_delete=models.SET_NULL,
        null=True,
        blank=True,
        related_name='used_for_video'
    )

    def __str__(self):
        return f"Image Settings - {self.scene}"
```

---

### 4. Video Models

#### Video (Basic)

```typescript
// TypeScript
export interface Video {
  id: string;
  name: string;
  gcsUri: string;
  signedUri: string;
  gcsFusePath: string;
  mimeType: string;
  duration: number;
  frameUris?: Image[];
}
```

```python
# Python (dataclass)
@dataclass
class Video:
    id: str
    name: str
    gcs_uri: str
    signed_uri: str
    gcs_fuse_path: str
    mime_type: str
    duration: float
    frames_uris: list[str] | None = field(default_factory=list)
```

```python
# Django Model
class Video(models.Model):
    id = models.UUIDField(primary_key=True, default=uuid.uuid4)
    scene = models.ForeignKey(Scene, on_delete=models.CASCADE, related_name='videos', null=True)
    story = models.ForeignKey(Story, on_delete=models.CASCADE, related_name='final_videos', null=True)
    name = models.CharField(max_length=255)
    gcs_uri = models.URLField(max_length=500)
    signed_uri = models.URLField(max_length=1000)
    gcs_fuse_path = models.CharField(max_length=500)
    mime_type = models.CharField(max_length=50, default='video/mp4')
    duration = models.FloatField()
    frames = models.ManyToManyField(Image, related_name='video_frames', blank=True)
    created_at = models.DateTimeField(auto_now_add=True)

    def __str__(self):
        return self.name
```

#### Transition Enum

```typescript
// TypeScript
export enum Transition {
  X_FADE = 'X_FADE',
  WIPE = 'WIPE',
  ZOOM = 'ZOOM',
  ZOOM_WARP = 'ZOOM_WARP',
  DIP_TO_BLACK = 'DIP_TO_BLACK',
  CONCATENATE = 'CONCATENATE',
  BLUR = 'BLUR',
  SLIDE = 'SLIDE',
  SLIDE_WARP = 'SLIDE_WARP',
}
```

```python
# Django Model
class Transition(models.TextChoices):
    X_FADE = 'X_FADE', 'Cross Fade'
    WIPE = 'WIPE', 'Wipe'
    ZOOM = 'ZOOM', 'Zoom'
    ZOOM_WARP = 'ZOOM_WARP', 'Zoom Warp'
    DIP_TO_BLACK = 'DIP_TO_BLACK', 'Dip to Black'
    CONCATENATE = 'CONCATENATE', 'Concatenate'
    BLUR = 'BLUR', 'Blur'
    SLIDE = 'SLIDE', 'Slide'
    SLIDE_WARP = 'SLIDE_WARP', 'Slide Warp'
```

#### VideoGenerationSettings

```typescript
// TypeScript
export interface VideoGenerationSettings {
  selectedVideo?: Video;
  prompt: string;
  durationInSecs: number;
  aspectRatio?: string;
  framesPerSec?: number;
  personGeneration?: string;
  outputResolution?: string;
  sampleCount?: number;
  seed?: number;
  negativePrompt?: string;
  transition?: Transition;
  enhancePrompt: boolean;
  generateAudio: boolean;
  includeVideoSegment: boolean;
  regenerateVideo: boolean;
  cutVideo: boolean;
  startSeconds?: number;
  startFrame?: number;
  endSeconds?: number;
  endFrame?: number;
  generatedVideos: Video[];
}
```

```python
# Django Model
class VideoGenerationSettings(models.Model):
    ASPECT_RATIO_CHOICES = [
        ('16:9', '16:9 Landscape'),
        ('9:16', '9:16 Portrait'),
        ('1:1', '1:1 Square'),
    ]

    RESOLUTION_CHOICES = [
        ('720p', '720p HD'),
        ('1080p', '1080p Full HD'),
    ]

    scene = models.OneToOneField(Scene, on_delete=models.CASCADE, related_name='video_settings')
    prompt = models.TextField()
    duration_in_secs = models.IntegerField(default=5)
    aspect_ratio = models.CharField(max_length=10, choices=ASPECT_RATIO_CHOICES, default='16:9')
    frames_per_sec = models.IntegerField(default=24)
    person_generation = models.CharField(max_length=20, default='allow_adult')
    output_resolution = models.CharField(max_length=10, choices=RESOLUTION_CHOICES, default='1080p')
    sample_count = models.IntegerField(default=1)
    seed = models.IntegerField(null=True, blank=True)
    negative_prompt = models.TextField(blank=True)
    transition = models.CharField(max_length=20, choices=Transition.choices, null=True, blank=True)

    # Flags
    enhance_prompt = models.BooleanField(default=True)
    generate_audio = models.BooleanField(default=False)
    include_video_segment = models.BooleanField(default=True)
    regenerate_video = models.BooleanField(default=False)
    cut_video = models.BooleanField(default=False)

    # Video cutting parameters
    start_seconds = models.FloatField(null=True, blank=True)
    start_frame = models.IntegerField(null=True, blank=True)
    end_seconds = models.FloatField(null=True, blank=True)
    end_frame = models.IntegerField(null=True, blank=True)

    selected_video = models.ForeignKey(
        Video,
        on_delete=models.SET_NULL,
        null=True,
        blank=True,
        related_name='used_in_settings'
    )

    def __str__(self):
        return f"Video Settings - {self.scene}"
```

---

## Request/Response Models

### 1. Text Generation Models

#### StoriesGenerationRequest

```typescript
// TypeScript
export interface StoriesGenerationRequest {
  num_stories: number;
  creative_brief_idea: string;
  target_audience: string;
  brand_guidelines?: string;
  video_format: string;
  num_scenes: number;
}
```

```python
# Python (Pydantic)
class StoriesGenerationRequest(BaseModel):
    num_stories: int
    creative_brief_idea: str
    target_audience: str
    brand_guidelines: Optional[str] = None
    video_format: str
    num_scenes: int
```

```python
# Django Serializer
from rest_framework import serializers

class StoriesGenerationRequestSerializer(serializers.Serializer):
    num_stories = serializers.IntegerField(min_value=1, max_value=10)
    creative_brief_idea = serializers.CharField()
    target_audience = serializers.CharField()
    brand_guidelines = serializers.CharField(required=False, allow_blank=True)
    video_format = serializers.CharField(default='YouTube')
    num_scenes = serializers.IntegerField(min_value=3, max_value=10)
```

#### StoryItem & SceneItem

```python
# Python (dataclass)
@dataclass
class SceneItem:
    number: int
    description: str
    brand_guidelines_alignment: str | None = None
    image_prompt: str | None = None

@dataclass
class StoryItem:
    id: str
    title: str
    description: str
    brand_guidelines_adherence: str
    abcd_adherence: str
    scenes: list[SceneItem]
```

```python
# Django Serializer
class SceneItemSerializer(serializers.Serializer):
    number = serializers.IntegerField()
    description = serializers.CharField()
    brand_guidelines_alignment = serializers.CharField(required=False)
    image_prompt = serializers.CharField(required=False)

class StoryItemSerializer(serializers.Serializer):
    id = serializers.UUIDField()
    title = serializers.CharField()
    description = serializers.CharField()
    brand_guidelines_adherence = serializers.CharField()
    abcd_adherence = serializers.CharField()
    scenes = SceneItemSerializer(many=True)
```

---

### 2. Image Generation Models

#### CreativeDirection

```python
# Python (Pydantic)
class CreativeDirection(BaseModel):
    aspect_ratio: str | None = "1:1"
    model: str = "imagen-4.0-generate-001"
    number_of_images: int | None = 1
    output_mime_type: Optional[str] = "image/png"
    person_generation: str | None = "allow_adult"
    safety_filter_level: types.SafetyFilterLevel | None = types.SafetyFilterLevel.BLOCK_ONLY_HIGH
    output_gcs_uri: Optional[str] = None
    language: types.ImagePromptLanguage | None = types.ImagePromptLanguage.en
    output_compression_quality: int | None = 75
    negative_prompt: str | None = None
    enhance_prompt: bool | None = True
    seed: int | None = None
```

#### ImageGenerationRequest & Response

```typescript
// TypeScript
export interface ImageGenerationRequest {
  scenes: ImageSceneRequest[];
}

export interface ImageGenerationResponse {
  scene_ids: string;
  segment_number: number;
  done: boolean;
  operation_name: string;
  execution_message: string;
  images: ImageItem[];
}
```

```python
# Python (dataclass)
@dataclass
class ImageGenerationResponse:
    scene_ids: str
    segment_number: int
    done: bool
    operation_name: str
    execution_message: str
    images: list[Image]
```

---

### 3. Video Generation Models

#### VideoSegmentRequest

```typescript
// TypeScript
export interface VideoSegmentRequest {
  scene_id: string;
  segment_number: number;
  prompt: string;
  seed_image?: ImageItem;
  duration_in_secs?: number;
  aspect_ratio?: string;
  frames_per_sec?: number;
  person_generation?: string;
  outputResolution?: string;
  sample_count?: number;
  seed?: number;
  negative_prompt?: string;
  transition?: Transition;
  generate_audio: boolean;
  enhance_prompt: boolean;
  use_last_frame: boolean;
  include_video_segment: boolean;
  generate_video_frames: boolean;
  regenerate_video_segment: boolean;
  cut_video: boolean;
  start_seconds?: number;
  start_frame?: number;
  end_seconds?: number;
  end_frame?: number;
  selected_video?: VideoItem;
}
```

```python
# Django Serializer
class VideoSegmentRequestSerializer(serializers.Serializer):
    scene_id = serializers.UUIDField()
    segment_number = serializers.IntegerField()
    prompt = serializers.CharField()
    seed_image = ImageItemSerializer(required=False)
    duration_in_secs = serializers.IntegerField(default=5, min_value=5, max_value=8)
    aspect_ratio = serializers.ChoiceField(choices=['16:9', '9:16', '1:1'], default='16:9')
    frames_per_sec = serializers.IntegerField(default=24)
    person_generation = serializers.CharField(default='allow_adult')
    output_resolution = serializers.ChoiceField(choices=['720p', '1080p'], default='1080p')
    sample_count = serializers.IntegerField(default=1, min_value=1, max_value=4)
    seed = serializers.IntegerField(required=False)
    negative_prompt = serializers.CharField(required=False, allow_blank=True)
    transition = serializers.ChoiceField(choices=Transition.choices, required=False)
    generate_audio = serializers.BooleanField(default=False)
    enhance_prompt = serializers.BooleanField(default=True)
    use_last_frame = serializers.BooleanField(default=False)
    include_video_segment = serializers.BooleanField(default=True)
    generate_video_frames = serializers.BooleanField(default=False)
    regenerate_video_segment = serializers.BooleanField(default=False)
    cut_video = serializers.BooleanField(default=False)
    start_seconds = serializers.FloatField(required=False)
    start_frame = serializers.IntegerField(required=False)
    end_seconds = serializers.FloatField(required=False)
    end_frame = serializers.IntegerField(required=False)
    selected_video = VideoItemSerializer(required=False)
```

---

### 4. File Upload Models

```python
# Python (dataclass)
@dataclass
class UploadedFile:
    name: str
    gcs_uri: str
    signed_uri: str
    gcs_fuse_path: str
    mime_type: str
```

```python
# Django Model
class UploadedFile(models.Model):
    id = models.UUIDField(primary_key=True, default=uuid.uuid4)
    user = models.ForeignKey(User, on_delete=models.CASCADE, related_name='uploaded_files')
    name = models.CharField(max_length=255)
    gcs_uri = models.URLField(max_length=500)
    signed_uri = models.URLField(max_length=1000)
    gcs_fuse_path = models.CharField(max_length=500)
    mime_type = models.CharField(max_length=100)
    file_type = models.CharField(max_length=50)  # 'creative_brief', 'brand_guidelines', 'reference_image'
    uploaded_at = models.DateTimeField(auto_now_add=True)

    class Meta:
        ordering = ['-uploaded_at']

    def __str__(self):
        return self.name
```

---

## Database Schema (PostgreSQL)

### Complete Django Models Structure

```python
# models.py
import uuid
from django.db import models
from django.contrib.auth import get_user_model

User = get_user_model()

class Story(models.Model):
    # Core fields
    id = models.UUIDField(primary_key=True, default=uuid.uuid4, editable=False)
    title = models.CharField(max_length=255)
    description = models.TextField()
    brand_guidelines_adherence = models.TextField()
    abcd_adherence = models.TextField()

    # Ownership
    owner = models.ForeignKey(User, on_delete=models.CASCADE, related_name='stories')
    share_with = models.ManyToManyField(User, related_name='shared_stories', blank=True)

    # Metadata
    created_at = models.DateTimeField(auto_now_add=True)
    updated_at = models.DateTimeField(auto_now=True)

    class Meta:
        verbose_name_plural = 'Stories'
        ordering = ['-updated_at']
        indexes = [
            models.Index(fields=['owner', '-updated_at']),
        ]

class Scene(models.Model):
    # Core fields
    id = models.UUIDField(primary_key=True, default=uuid.uuid4, editable=False)
    story = models.ForeignKey(Story, on_delete=models.CASCADE, related_name='scenes')
    number = models.IntegerField()
    description = models.TextField()
    image_prompt = models.TextField()
    video_prompt = models.TextField(blank=True)

    # Configuration
    scene_type = models.IntegerField(choices=[(1, 'Image'), (2, 'Video')], default=1)
    image_uri = models.JSONField(default=list)
    scene_ids = models.JSONField(default=list)
    creative_direction = models.JSONField(null=True, blank=True)
    reference_images = models.JSONField(null=True, blank=True)
    use_reference_image_for_image = models.BooleanField(default=False)
    edit_mode = models.CharField(max_length=50, default='EDIT_MODE_DEFAULT')

    class Meta:
        ordering = ['number']
        unique_together = ['story', 'number']
        indexes = [
            models.Index(fields=['story', 'number']),
        ]

class Image(models.Model):
    id = models.UUIDField(primary_key=True, default=uuid.uuid4, editable=False)
    scene = models.ForeignKey(Scene, on_delete=models.CASCADE, related_name='images')
    name = models.CharField(max_length=255)
    gcs_uri = models.URLField(max_length=500)
    signed_uri = models.URLField(max_length=1000)
    gcs_fuse_path = models.CharField(max_length=500)
    mime_type = models.CharField(max_length=50)
    created_at = models.DateTimeField(auto_now_add=True)

    class Meta:
        ordering = ['created_at']

class Video(models.Model):
    id = models.UUIDField(primary_key=True, default=uuid.uuid4, editable=False)
    scene = models.ForeignKey(Scene, on_delete=models.CASCADE, related_name='videos', null=True, blank=True)
    story = models.ForeignKey(Story, on_delete=models.CASCADE, related_name='final_videos', null=True, blank=True)
    name = models.CharField(max_length=255)
    gcs_uri = models.URLField(max_length=500)
    signed_uri = models.URLField(max_length=1000)
    gcs_fuse_path = models.CharField(max_length=500)
    mime_type = models.CharField(max_length=50, default='video/mp4')
    duration = models.FloatField()
    frames = models.ManyToManyField(Image, related_name='video_frames', blank=True)
    created_at = models.DateTimeField(auto_now_add=True)

    class Meta:
        ordering = ['created_at']

class ImageGenerationSettings(models.Model):
    scene = models.OneToOneField(Scene, on_delete=models.CASCADE, related_name='image_settings')
    prompt = models.TextField()
    num_images = models.IntegerField(default=1)
    aspect_ratio = models.CharField(max_length=10, default='1:1')
    output_mime_type = models.CharField(max_length=20, default='image/png')
    compression_quality = models.IntegerField(default=75)
    language = models.CharField(max_length=10, default='en')
    safety_filter_level = models.CharField(max_length=50, default='BLOCK_ONLY_HIGH')
    person_generation = models.CharField(max_length=20, default='allow_adult')
    seed = models.IntegerField(null=True, blank=True)
    negative_prompt = models.TextField(blank=True)
    use_reference_image = models.BooleanField(default=False)
    edit_mode = models.CharField(max_length=50, default='EDIT_MODE_DEFAULT')
    selected_image_for_video = models.ForeignKey(
        Image, on_delete=models.SET_NULL, null=True, blank=True, related_name='used_for_video'
    )

class VideoGenerationSettings(models.Model):
    scene = models.OneToOneField(Scene, on_delete=models.CASCADE, related_name='video_settings')
    prompt = models.TextField()
    duration_in_secs = models.IntegerField(default=5)
    aspect_ratio = models.CharField(max_length=10, default='16:9')
    frames_per_sec = models.IntegerField(default=24)
    person_generation = models.CharField(max_length=20, default='allow_adult')
    output_resolution = models.CharField(max_length=10, default='1080p')
    sample_count = models.IntegerField(default=1)
    seed = models.IntegerField(null=True, blank=True)
    negative_prompt = models.TextField(blank=True)
    transition = models.CharField(max_length=20, null=True, blank=True)
    enhance_prompt = models.BooleanField(default=True)
    generate_audio = models.BooleanField(default=False)
    include_video_segment = models.BooleanField(default=True)
    regenerate_video = models.BooleanField(default=False)
    cut_video = models.BooleanField(default=False)
    start_seconds = models.FloatField(null=True, blank=True)
    start_frame = models.IntegerField(null=True, blank=True)
    end_seconds = models.FloatField(null=True, blank=True)
    end_frame = models.IntegerField(null=True, blank=True)
    selected_video = models.ForeignKey(
        Video, on_delete=models.SET_NULL, null=True, blank=True, related_name='used_in_settings'
    )
```

### Database Relationships

```
User
  └── stories (1:N)
        └── scenes (1:N)
              ├── images (1:N)
              ├── videos (1:N)
              ├── image_settings (1:1)
              └── video_settings (1:1)

Story
  └── final_videos (1:N)  # Merged final videos

Image
  └── video_frames (N:M)  # Images used as video frames

ImageGenerationSettings
  └── selected_image_for_video (N:1 → Image)

VideoGenerationSettings
  └── selected_video (N:1 → Video)
```

---

## Data Migration from Firestore to PostgreSQL

### Migration Script Example

```python
# migrate_firestore_to_postgres.py
from google.cloud import firestore
from django.contrib.auth import get_user_model
from api.models import Story, Scene, Image, Video

User = get_user_model()
db = firestore.Client()

def migrate_stories():
    users_ref = db.collection('users')
    users = users_ref.stream()

    for user_doc in users:
        user_id = user_doc.id
        user, _ = User.objects.get_or_create(email=user_id)

        stories_ref = users_ref.document(user_id).collection('stories')
        stories = stories_ref.stream()

        for story_doc in stories:
            story_data = story_doc.to_dict()

            # Create Story
            story = Story.objects.create(
                id=story_data['id'],
                title=story_data['title'],
                description=story_data['description'],
                brand_guidelines_adherence=story_data.get('brandGuidelinesAdherence', ''),
                abcd_adherence=story_data.get('abcdAdherence', ''),
                owner=user
            )

            # Create Scenes
            for scene_data in story_data.get('scenes', []):
                scene = Scene.objects.create(
                    id=scene_data['id'],
                    story=story,
                    number=scene_data['number'],
                    description=scene_data['description'],
                    image_prompt=scene_data.get('imageGenerationSettings', {}).get('prompt', '')
                )

                # Create Images and Videos for each scene
                # ...

if __name__ == '__main__':
    migrate_stories()
```

---

## Summary

### Model Count
- **Django Models**: 7 core models (Story, Scene, Image, Video, ImageGenerationSettings, VideoGenerationSettings, UploadedFile)
- **TypeScript Interfaces**: 20+ interfaces
- **Python Dataclasses**: 10+ dataclasses

### Key Relationships
- User → Story (1:N)
- Story → Scene (1:N)
- Scene → Image (1:N)
- Scene → Video (1:N)
- Scene → ImageGenerationSettings (1:1)
- Scene → VideoGenerationSettings (1:1)

### Migration Priority
1. **High**: Story, Scene, User models
2. **Medium**: Image, Video models
3. **Low**: Settings models (can use JSONField initially)

---

**Next**: See API_REFERENCE.md for complete API documentation
