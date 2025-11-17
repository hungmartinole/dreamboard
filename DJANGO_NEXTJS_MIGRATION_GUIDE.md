# Django + Next.js Migration Guide

## Complete Step-by-Step Migration Plan

This guide provides detailed instructions for migrating DreamBoard from FastAPI + Angular to Django + Next.js while maintaining feature parity.

---

## Phase 1: Project Setup (Week 1)

### 1.1 Django Backend Setup

#### Initialize Django Project

```bash
# Create Django project
mkdir dreamboard-backend
cd dreamboard-backend

# Create virtual environment
python3.12 -m venv venv
source venv/bin/activate

# Install Django and dependencies
pip install Django==5.0
pip install djangorestframework==3.14.0
pip install django-cors-headers==4.3.1
pip install psycopg2-binary==2.9.9
pip install celery==5.3.4
pip install redis==5.0.1
pip install django-storages[google]==1.14

# Create Django project
django-admin startproject dreamboard .

# Create API app
python manage.py startapp api
```

#### Configure Settings

```python
# settings.py
INSTALLED_APPS = [
    'django.contrib.admin',
    'django.contrib.auth',
    'django.contrib.contenttypes',
    'django.contrib.sessions',
    'django.contrib.messages',
    'django.contrib.staticfiles',
    'rest_framework',
    'corsheaders',
    'api',
]

MIDDLEWARE = [
    'corsheaders.middleware.CorsMiddleware',
    'django.middleware.security.SecurityMiddleware',
    'django.contrib.sessions.middleware.SessionMiddleware',
    'django.middleware.common.CommonMiddleware',
    'django.middleware.csrf.CsrfViewMiddleware',
    'django.contrib.auth.middleware.AuthenticationMiddleware',
    'django.contrib.messages.middleware.MessageMiddleware',
    'django.middleware.clickjacking.XFrameOptionsMiddleware',
]

# CORS
CORS_ALLOWED_ORIGINS = [
    "http://localhost:3000",
    "https://your-frontend-url.com",
]

# Database
DATABASES = {
    'default': {
        'ENGINE': 'django.db.backends.postgresql',
        'NAME': os.getenv('DB_NAME', 'dreamboard'),
        'USER': os.getenv('DB_USER', 'postgres'),
        'PASSWORD': os.getenv('DB_PASSWORD'),
        'HOST': os.getenv('DB_HOST', 'localhost'),
        'PORT': os.getenv('DB_PORT', '5432'),
    }
}

# Celery
CELERY_BROKER_URL = 'redis://localhost:6379/0'
CELERY_RESULT_BACKEND = 'redis://localhost:6379/0'

# Django Storages (GCS)
DEFAULT_FILE_STORAGE = 'storages.backends.gcloud.GoogleCloudStorage'
GS_BUCKET_NAME = os.getenv('GCS_BUCKET')
GS_PROJECT_ID = os.getenv('PROJECT_ID')
```

### 1.2 Next.js Frontend Setup

```bash
# Create Next.js app
npx create-next-app@latest dreamboard-frontend --typescript --tailwind --app

cd dreamboard-frontend

# Install dependencies
npm install @mui/material @emotion/react @emotion/styled
npm install next-auth
npm install swr  # For data fetching
npm install zustand  # For state management
```

#### Configure Next.js

```typescript
// next.config.js
module.exports = {
  async rewrites() {
    return [
      {
        source: '/api/backend/:path*',
        destination: process.env.NEXT_PUBLIC_BACKEND_URL + '/:path*',
      },
    ];
  },
};
```

```typescript
// .env.local
NEXT_PUBLIC_BACKEND_URL=http://localhost:8000/api
NEXTAUTH_URL=http://localhost:3000
NEXTAUTH_SECRET=your-secret-key
GOOGLE_CLIENT_ID=your-client-id
GOOGLE_CLIENT_SECRET=your-client-secret
```

### 1.3 Database Setup

```bash
# Create PostgreSQL database
createdb dreamboard

# Run migrations
python manage.py makemigrations
python manage.py migrate

# Create superuser
python manage.py createsuperuser
```

---

## Phase 2: Data Models Migration (Week 2)

### 2.1 Create Django Models

```python
# api/models.py
import uuid
from django.db import models
from django.contrib.auth import get_user_model

User = get_user_model()

class Story(models.Model):
    """Complete migration from MIGRATION_OVERVIEW.md -> DATA_MODELS.md"""
    id = models.UUIDField(primary_key=True, default=uuid.uuid4, editable=False)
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

class Scene(models.Model):
    """Scene model with all settings"""
    # See DATA_MODELS.md for complete implementation
    pass

class Image(models.Model):
    """Image model"""
    # See DATA_MODELS.md for complete implementation
    pass

class Video(models.Model):
    """Video model"""
    # See DATA_MODELS.md for complete implementation
    pass
```

### 2.2 Create Serializers

```python
# api/serializers.py
from rest_framework import serializers
from .models import Story, Scene, Image, Video

class ImageSerializer(serializers.ModelSerializer):
    class Meta:
        model = Image
        fields = '__all__'

class VideoSerializer(serializers.ModelSerializer):
    class Meta:
        model = Video
        fields = '__all__'

class SceneSerializer(serializers.ModelSerializer):
    images = ImageSerializer(many=True, read_only=True)
    videos = VideoSerializer(many=True, read_only=True)

    class Meta:
        model = Scene
        fields = '__all__'

class StorySerializer(serializers.ModelSerializer):
    scenes = SceneSerializer(many=True, read_only=True)
    final_videos = VideoSerializer(many=True, read_only=True)

    class Meta:
        model = Story
        fields = '__all__'
        read_only_fields = ['owner', 'created_at', 'updated_at']
```

### 2.3 Migrate Data from Firestore

```python
# management/commands/migrate_firestore.py
from django.core.management.base import BaseCommand
from google.cloud import firestore
from api.models import Story, Scene

class Command(BaseCommand):
    help = 'Migrate data from Firestore to PostgreSQL'

    def handle(self, *args, **options):
        db = firestore.Client()
        users_ref = db.collection('users')

        for user_doc in users_ref.stream():
            user_id = user_doc.id
            stories_ref = users_ref.document(user_id).collection('stories')

            for story_doc in stories_ref.stream():
                story_data = story_doc.to_dict()
                # Create Story and Scenes
                # See DATA_MODELS.md for complete implementation
                pass
```

Run migration:
```bash
python manage.py migrate_firestore
```

---

## Phase 3: Backend Services Migration (Weeks 3-4)

### 3.1 Port Service Layer

Create Django services directory:

```python
# services/gemini_service.py
"""Port from backend/app/services/gemini_service.py"""
class GeminiService:
    def __init__(self, project_id: str):
        self.project_id = project_id

    def execute_gemini_with_genai(self, prompt: str, llm_params=None):
        # Copy implementation from FastAPI version
        pass
```

```python
# services/storage_service.py
"""Port from backend/app/services/storage_service.py"""
from django.conf import settings
from google.cloud import storage

class StorageService:
    def __init__(self, storage_folder_name=None):
        self.bucket_name = settings.GS_BUCKET_NAME
        # Copy implementation
        pass
```

```python
# services/text/text_generator.py
"""Port from backend/app/services/text/text_generator.py"""
from services.gemini_service import GeminiService
from prompts.text_prompts_library import prompts

class TextGenerator:
    def __init__(self, project_id: str, location: str):
        self.gemini_service = GeminiService(project_id)

    def brainstorm_stories(self, creative_brief_idea, target_audience, ...):
        # Copy implementation from FastAPI version
        pass
```

### 3.2 Create Celery Tasks

```python
# api/tasks.py
from celery import shared_task
from services.text.text_generator import TextGenerator
from services.image.image_generator import ImageGenerator
from services.video.video_generator import VideoGenerator
from django.conf import settings

@shared_task
def brainstorm_stories_task(params):
    generator = TextGenerator(
        settings.PROJECT_ID,
        settings.LOCATION
    )
    stories = generator.brainstorm_stories(**params)
    return stories

@shared_task
def generate_images_task(story_id, scenes):
    generator = ImageGenerator(
        settings.PROJECT_ID,
        settings.LOCATION,
        settings.GS_BUCKET_NAME
    )
    responses = generator.generate_images_from_scenes(story_id, scenes)
    return responses

@shared_task
def generate_videos_task(story_id, video_segments):
    generator = VideoGenerator(
        settings.PROJECT_ID,
        settings.LOCATION,
        settings.GS_BUCKET_NAME
    )
    responses = generator.generate_videos_from_scenes(story_id, video_segments)
    return responses

@shared_task
def merge_videos_task(story_id, video_segments, output_file_name):
    generator = VideoGenerator(
        settings.PROJECT_ID,
        settings.LOCATION,
        settings.GS_BUCKET_NAME
    )
    response = generator.merge_videos(story_id, video_segments, output_file_name)
    return response
```

### 3.3 Create Celery Configuration

```python
# dreamboard/celery.py
import os
from celery import Celery

os.setdefault('DJANGO_SETTINGS_MODULE', 'dreamboard.settings')

app = Celery('dreamboard')
app.config_from_object('django.conf:settings', namespace='CELERY')
app.autodiscover_tasks()
```

```python
# dreamboard/__init__.py
from .celery import app as celery_app

__all__ = ('celery_app',)
```

---

## Phase 4: API Endpoints Migration (Weeks 5-6)

### 4.1 Create ViewSets

```python
# api/views.py
from rest_framework import viewsets, status
from rest_framework.decorators import action
from rest_framework.response import Response
from rest_framework.permissions import IsAuthenticated
from celery.result import AsyncResult
from .models import Story
from .serializers import *
from .tasks import *

class TextGenerationViewSet(viewsets.ViewSet):
    permission_classes = [IsAuthenticated]

    @action(detail=False, methods=['post'])
    def brainstorm_stories(self, request):
        serializer = StoriesGenerationRequestSerializer(data=request.data)
        serializer.is_valid(raise_exception=True)

        task = brainstorm_stories_task.delay(serializer.validated_data)

        return Response({
            'task_id': task.id,
            'status': 'processing'
        }, status=status.HTTP_202_ACCEPTED)

    @action(detail=False, methods=['post'])
    def brainstorm_scenes(self, request):
        # Implementation
        pass

    @action(detail=False, methods=['post'])
    def enhance_image_prompt(self, request):
        # Implementation
        pass

class ImageGenerationViewSet(viewsets.ViewSet):
    permission_classes = [IsAuthenticated]

    @action(detail=True, methods=['post'])
    def generate_image(self, request, pk=None):
        """pk is story_id"""
        story = Story.objects.get(id=pk, owner=request.user)
        serializer = ImageGenerationRequestSerializer(data=request.data)
        serializer.is_valid(raise_exception=True)

        task = generate_images_task.delay(str(story.id), serializer.validated_data)

        return Response({
            'task_id': task.id,
            'status': 'processing'
        }, status=status.HTTP_202_ACCEPTED)

class VideoGenerationViewSet(viewsets.ViewSet):
    permission_classes = [IsAuthenticated]

    @action(detail=True, methods=['post'])
    def generate_videos_from_scenes(self, request, pk=None):
        # Implementation
        pass

    @action(detail=True, methods=['post'])
    def merge_videos(self, request, pk=None):
        # Implementation
        pass

class StoryStorageViewSet(viewsets.ModelViewSet):
    permission_classes = [IsAuthenticated]
    serializer_class = StorySerializer

    def get_queryset(self):
        return Story.objects.filter(owner=self.request.user)

    def perform_create(self, serializer):
        serializer.save(owner=self.request.user)
```

### 4.2 Configure URLs

```python
# api/urls.py
from django.urls import path, include
from rest_framework.routers import DefaultRouter
from . import views

router = DefaultRouter()
router.register(r'text_generation', views.TextGenerationViewSet, basename='text-generation')
router.register(r'image_generation', views.ImageGenerationViewSet, basename='image-generation')
router.register(r'video_generation', views.VideoGenerationViewSet, basename='video-generation')
router.register(r'story_storage', views.StoryStorageViewSet, basename='story')

urlpatterns = [
    path('', include(router.urls)),
]
```

```python
# dreamboard/urls.py
from django.contrib import admin
from django.urls import path, include

urlpatterns = [
    path('admin/', admin.site.urls),
    path('api/', include('api.urls')),
]
```

---

## Phase 5: Frontend Migration (Weeks 7-9)

### 5.1 Setup Authentication (NextAuth.js)

```typescript
// app/api/auth/[...nextauth]/route.ts
import NextAuth from 'next-auth';
import GoogleProvider from 'next-auth/providers/google';

const handler = NextAuth({
  providers: [
    GoogleProvider({
      clientId: process.env.GOOGLE_CLIENT_ID!,
      clientSecret: process.env.GOOGLE_CLIENT_SECRET!,
    }),
  ],
  callbacks: {
    async jwt({ token, account }) {
      if (account) {
        token.accessToken = account.access_token;
      }
      return token;
    },
    async session({ session, token }) {
      session.accessToken = token.accessToken;
      return session;
    },
  },
});

export { handler as GET, handler as POST };
```

### 5.2 Create Context for State Management

```typescript
// context/StoryContext.tsx
'use client';
import { createContext, useContext, useState, ReactNode } from 'react';
import { VideoStory, VideoScene } from '@/types/models';

interface StoryContextType {
  currentStory: VideoStory | null;
  setCurrentStory: (story: VideoStory | null) => void;
  selectedTabIndex: number;
  setSelectedTabIndex: (index: number) => void;
}

const StoryContext = createContext<StoryContextType | null>(null);

export function StoryProvider({ children }: { children: ReactNode }) {
  const [currentStory, setCurrentStory] = useState<VideoStory | null>(null);
  const [selectedTabIndex, setSelectedTabIndex] = useState(0);

  return (
    <StoryContext.Provider
      value={{
        currentStory,
        setCurrentStory,
        selectedTabIndex,
        setSelectedTabIndex,
      }}
    >
      {children}
    </StoryContext.Provider>
  );
}

export function useStory() {
  const context = useContext(StoryContext);
  if (!context) throw new Error('useStory must be used within StoryProvider');
  return context;
}
```

### 5.3 Create API Hooks

```typescript
// hooks/useTextGeneration.ts
import { useState } from 'react';
import { useSession } from 'next-auth/react';

export function useTextGeneration() {
  const { data: session } = useSession();
  const [loading, setLoading] = useState(false);
  const [error, setError] = useState<string | null>(null);

  const generateStories = async (request: StoriesGenerationRequest) => {
    setLoading(true);
    setError(null);

    try {
      const response = await fetch('/api/backend/text_generation/brainstorm_stories/', {
        method: 'POST',
        headers: {
          'Content-Type': 'application/json',
          'Authorization': `Bearer ${session?.accessToken}`,
        },
        body: JSON.stringify(request),
      });

      if (!response.ok) throw new Error('Failed to generate stories');

      const data = await response.json();
      return data;
    } catch (err) {
      setError(err.message);
      throw err;
    } finally {
      setLoading(false);
    }
  };

  return { generateStories, loading, error };
}
```

### 5.4 Migrate Components

#### LoginPage

```tsx
// app/login/page.tsx
'use client';
import { signIn, useSession } from 'next-auth/react';
import { useRouter } from 'next/navigation';
import { useEffect } from 'react';
import { Button } from '@mui/material';

export default function LoginPage() {
  const { data: session } = useSession();
  const router = useRouter();

  useEffect(() => {
    if (session) {
      router.push('/storyboard');
    }
  }, [session, router]);

  return (
    <div className="flex items-center justify-center min-h-screen">
      <div className="text-center">
        <h1 className="text-4xl font-bold mb-8">DreamBoard</h1>
        <Button
          variant="contained"
          onClick={() => signIn('google')}
        >
          Sign in with Google
        </Button>
      </div>
    </div>
  );
}
```

#### StoryboardPage

```tsx
// app/storyboard/page.tsx
'use client';
import { useState } from 'react';
import { Tabs, Tab, Box } from '@mui/material';
import Brainstorm from '@/components/Brainstorm';
import SceneBuilder from '@/components/SceneBuilder';
import PostProduction from '@/components/PostProduction';
import { useStory } from '@/context/StoryContext';

export default function StoryboardPage() {
  const { selectedTabIndex, setSelectedTabIndex } = useStory();

  return (
    <div className="p-6">
      <Tabs value={selectedTabIndex} onChange={(e, val) => setSelectedTabIndex(val)}>
        <Tab label="Brainstorm" />
        <Tab label="Scene Builder" />
        <Tab label="Post-Production" />
      </Tabs>

      <Box className="mt-4">
        {selectedTabIndex === 0 && <Brainstorm />}
        {selectedTabIndex === 1 && <SceneBuilder />}
        {selectedTabIndex === 2 && <PostProduction />}
      </Box>
    </div>
  );
}
```

#### Brainstorm Component

```tsx
// components/Brainstorm.tsx
'use client';
import { useState } from 'react';
import { TextField, Button, CircularProgress } from '@mui/material';
import { useTextGeneration } from '@/hooks/useTextGeneration';
import { useStory } from '@/context/StoryContext';
import StoryCard from './StoryCard';

export default function Brainstorm() {
  const [creativeBrief, setCreativeBrief] = useState('');
  const [targetAudience, setTargetAudience] = useState('');
  const [numStories, setNumStories] = useState(3);
  const [numScenes, setNumScenes] = useState(5);
  const [stories, setStories] = useState([]);

  const { generateStories, loading } = useTextGeneration();
  const { setCurrentStory, setSelectedTabIndex } = useStory();

  const handleGenerate = async () => {
    const result = await generateStories({
      creative_brief_idea: creativeBrief,
      target_audience: targetAudience,
      num_stories: numStories,
      num_scenes: numScenes,
      video_format: 'YouTube',
    });
    setStories(result);
  };

  const handleSelectStory = (story) => {
    setCurrentStory(story);
    setSelectedTabIndex(1); // Move to Scene Builder
  };

  return (
    <div className="space-y-4">
      <TextField
        fullWidth
        multiline
        rows={4}
        label="Creative Brief"
        value={creativeBrief}
        onChange={(e) => setCreativeBrief(e.target.value)}
      />

      <TextField
        fullWidth
        label="Target Audience"
        value={targetAudience}
        onChange={(e) => setTargetAudience(e.target.value)}
      />

      <Button
        variant="contained"
        onClick={handleGenerate}
        disabled={loading}
      >
        {loading ? <CircularProgress size={24} /> : 'Generate Stories'}
      </Button>

      <div className="grid grid-cols-3 gap-4">
        {stories.map((story) => (
          <StoryCard
            key={story.id}
            story={story}
            onSelect={() => handleSelectStory(story)}
          />
        ))}
      </div>
    </div>
  );
}
```

---

## Phase 6: Video Processing Migration (Week 10)

### 6.1 Port TransitionsService

```python
# services/video/transitions_service.py
"""
CRITICAL: This is a 51KB file with complex video processing logic.
Must be ported carefully.
"""
from moviepy.editor import *
import numpy as np
from scipy import ndimage

class TransitionsService:
    def apply_transitions(self, video_clips, transition_type, duration=1.0):
        # Copy implementation from:
        # backend/app/services/video/transitions_service.py
        pass

    def apply_x_fade(self, clip1, clip2, duration):
        # CrossFade implementation
        pass

    def apply_wipe(self, clip1, clip2, duration, direction='left'):
        # Wipe implementation
        pass

    # ... all 9 transition types
```

### 6.2 Port Video Services

```python
# services/video/video_generator.py
# services/video/veo_api_service.py
# services/video/logo_service.py
# services/video/text_service.py
# services/video/frame_extractor_service.py
```

---

## Phase 7: Testing & Validation (Week 11)

### 7.1 Backend Tests

```python
# api/tests/test_api.py
from django.test import TestCase
from rest_framework.test import APIClient
from api.models import Story

class StoryAPITestCase(TestCase):
    def setUp(self):
        self.client = APIClient()

    def test_create_story(self):
        response = self.client.post('/api/story_storage/', {
            'title': 'Test Story',
            'description': 'Test'
        })
        self.assertEqual(response.status_code, 201)
```

### 7.2 Frontend Tests

```typescript
// __tests__/Brainstorm.test.tsx
import { render, screen } from '@testing-library/react';
import Brainstorm from '@/components/Brainstorm';

describe('Brainstorm Component', () => {
  it('renders creative brief input', () => {
    render(<Brainstorm />);
    expect(screen.getByLabelText('Creative Brief')).toBeInTheDocument();
  });
});
```

---

## Phase 8: Deployment (Week 12)

### 8.1 Docker Configuration

```dockerfile
# Backend Dockerfile
FROM python:3.12-slim

WORKDIR /app

COPY requirements.txt .
RUN pip install -r requirements.txt

COPY . .

CMD ["gunicorn", "dreamboard.wsgi:application", "--bind", "0.0.0.0:8000"]
```

```dockerfile
# Frontend Dockerfile
FROM node:20-alpine

WORKDIR /app

COPY package*.json ./
RUN npm ci

COPY . .
RUN npm run build

CMD ["npm", "start"]
```

### 8.2 Deploy to Cloud Run

```bash
# Build and push backend
gcloud builds submit --tag gcr.io/PROJECT_ID/dreamboard-backend
gcloud run deploy dreamboard-backend \
  --image gcr.io/PROJECT_ID/dreamboard-backend \
  --platform managed \
  --region us-central1 \
  --allow-unauthenticated

# Build and push frontend
gcloud builds submit --tag gcr.io/PROJECT_ID/dreamboard-frontend
gcloud run deploy dreamboard-frontend \
  --image gcr.io/PROJECT_ID/dreamboard-frontend \
  --platform managed \
  --region us-central1 \
  --allow-unauthenticated
```

---

## Migration Checklist

### Backend
- [ ] Django project setup
- [ ] PostgreSQL database configured
- [ ] All models created
- [ ] Firestore data migrated
- [ ] All services ported
- [ ] Celery configured
- [ ] All API endpoints implemented
- [ ] Tests passing
- [ ] Docker image built
- [ ] Deployed to Cloud Run

### Frontend
- [ ] Next.js project setup
- [ ] NextAuth configured
- [ ] All components ported
- [ ] All hooks created
- [ ] State management implemented
- [ ] All 18 components functional
- [ ] Tests passing
- [ ] Docker image built
- [ ] Deployed to Cloud Run

### Features
- [ ] Brainstorming workflow
- [ ] Image generation
- [ ] Video generation
- [ ] Scene building
- [ ] Post-production
- [ ] Transitions
- [ ] Logo overlay
- [ ] Text overlay
- [ ] Story management
- [ ] File uploads
- [ ] Authentication

---

**Estimated Timeline**: 12-13 weeks for complete migration with testing
**Team Size**: 2-3 developers recommended
**Risk Level**: Medium-High (complex video processing)

---

See other documentation files for detailed specifications.
