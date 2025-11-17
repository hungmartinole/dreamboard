# Frontend Architecture Documentation

## Overview

The DreamBoard frontend is built with **Angular 20.3.2** using TypeScript 5.9.2, following Angular's component-based architecture with service-oriented data management and RxJS for reactive programming.

## Architecture Pattern

```
┌────────────────────────────────────────────────────────────┐
│                    Angular Application                      │
│                    (app.component.ts)                       │
│         ┌─────────────┬──────────┬──────────────┐          │
│         │   Navbar    │  Sidebar │  Router      │          │
│         │  Component  │ Component│  Outlet      │          │
│         └─────────────┴──────────┴──────────────┘          │
└────────────────────────────────────────────────────────────┘
                              │
              ┌───────────────┴───────────────┐
              │                               │
         /login Route                   /storyboard Route
              │                               │
              ▼                               ▼
    ┌─────────────────┐          ┌─────────────────────────┐
    │ LoginComponent  │          │ StoryboardComponent     │
    └─────────────────┘          │  (Tab Navigation)       │
                                 └─────────────────────────┘
                                             │
                ┌────────────────────────────┼────────────────┐
                │                            │                │
                ▼                            ▼                ▼
        ┌──────────────┐          ┌──────────────┐  ┌────────────────┐
        │ Brainstorm   │          │ Scene        │  │ Post-Video     │
        │ Component    │          │ Builder      │  │ Production     │
        └──────────────┘          └──────────────┘  └────────────────┘
                │                        │                    │
                ▼                        ▼                    ▼
        ┌──────────────────────────────────────────────────────────┐
        │                    Angular Services                       │
        │  ┌────────────┬────────────┬───────────┬──────────────┐  │
        │  │Text Gen    │Image Gen   │Video Gen  │Story Storage │  │
        │  │Service     │Service     │Service    │Service       │  │
        │  └────────────┴────────────┴───────────┴──────────────┘  │
        └──────────────────────────────────────────────────────────┘
                                    │
                                    ▼
                ┌────────────────────────────────────┐
                │  Node.js Proxy Server              │
                │  (Authentication + Forwarding)     │
                └────────────────────────────────────┘
                                    │
                                    ▼
                        FastAPI Backend
```

## Directory Structure

```
frontend/
├── dreamboard/                          # Angular application
│   ├── src/
│   │   ├── app/
│   │   │   ├── app.component.ts         # Root component
│   │   │   ├── app.config.ts            # App configuration
│   │   │   ├── app.routes.ts            # Route definitions
│   │   │   ├── components/              # UI components (18 total)
│   │   │   │   ├── login/
│   │   │   │   │   ├── login.component.ts
│   │   │   │   │   ├── login.component.html
│   │   │   │   │   └── login.component.css
│   │   │   │   ├── storyboard/
│   │   │   │   │   └── storyboard.component.ts
│   │   │   │   ├── brainstorm/
│   │   │   │   │   └── brainstorm.component.ts
│   │   │   │   ├── scene-builder/
│   │   │   │   │   └── scene-builder.component.ts
│   │   │   │   ├── post-video-production/
│   │   │   │   │   └── post-video-production.component.ts
│   │   │   │   ├── stories-list/
│   │   │   │   ├── navbar/
│   │   │   │   ├── sidebar/
│   │   │   │   ├── image-scene-settings/
│   │   │   │   ├── video-scene-settings/
│   │   │   │   ├── file-uploader/
│   │   │   │   ├── frame-extraction/
│   │   │   │   ├── transitions-settings-dialog/
│   │   │   │   ├── scene-settings-dialog/
│   │   │   │   ├── new-story-dialog/
│   │   │   │   ├── confirm-dialog/
│   │   │   │   ├── snackbar/
│   │   │   │   └── stories/
│   │   │   ├── services/                # Angular services (7 core)
│   │   │   │   ├── auth/
│   │   │   │   │   ├── auth.service.ts
│   │   │   │   │   ├── auth-guard-log-in.service.ts
│   │   │   │   │   └── auth-guard-storyboard.service.ts
│   │   │   │   ├── text-generation.service.ts
│   │   │   │   ├── image-generation.service.ts
│   │   │   │   ├── video-generation.service.ts
│   │   │   │   ├── stories-storage.service.ts
│   │   │   │   ├── files-manager.service.ts
│   │   │   │   ├── frame-extraction.service.ts
│   │   │   │   └── components-communication.service.ts
│   │   │   ├── models/                  # TypeScript interfaces
│   │   │   │   ├── scene-models.ts
│   │   │   │   ├── story-models.ts
│   │   │   │   ├── image-gen-models.ts
│   │   │   │   ├── video-gen-models.ts
│   │   │   │   └── settings-models.ts
│   │   │   └── utils/                   # Utility functions
│   │   ├── environments/
│   │   │   ├── environment.ts           # Production config
│   │   │   ├── environment.development.ts # Dev config
│   │   │   └── environment-template.ts
│   │   ├── assets/                      # Static assets
│   │   ├── styles.css                   # Global styles
│   │   └── index.html                   # Entry HTML
│   ├── angular.json                     # Angular CLI config
│   ├── package.json
│   ├── tsconfig.json
│   └── Dockerfile
├── server/                              # Node.js proxy server
│   ├── server.js
│   └── package.json
├── Dockerfile                           # Multi-stage build
└── deploy_frontend.sh
```

## Components (18 Total)

### 1. AppComponent (Root Component)

**File**: `app.component.ts`

**Purpose**: Root component with navigation layout

**Structure**:
```typescript
@Component({
  selector: 'app-root',
  standalone: true,
  imports: [
    RouterOutlet,
    NavbarComponent,
    SidebarComponent
  ],
  template: `
    <app-navbar></app-navbar>
    <mat-drawer-container>
      <mat-drawer mode="side" opened>
        <app-sidebar></app-sidebar>
      </mat-drawer>
      <mat-drawer-content>
        <router-outlet></router-outlet>
      </mat-drawer-content>
    </mat-drawer-container>
  `
})
export class AppComponent {
  title = 'DreamBoard';
}
```

**Next.js Migration**:
```tsx
// app/layout.tsx
export default function RootLayout({ children }) {
  return (
    <html lang="en">
      <body>
        <Navbar />
        <div className="flex">
          <Sidebar />
          <main className="flex-1">
            {children}
          </main>
        </div>
      </body>
    </html>
  );
}
```

### 2. LoginComponent

**File**: `components/login/login.component.ts`

**Purpose**: Google OAuth authentication

**Key Features**:
- Google Sign-In integration
- Token storage
- Redirect after login

**Code Overview**:
```typescript
export class LoginComponent {
  constructor(private authService: AuthService) {}

  ngOnInit() {
    google.accounts.id.initialize({
      client_id: environment.clientID,
      callback: this.handleCredentialResponse.bind(this)
    });
  }

  handleCredentialResponse(response: any) {
    this.authService.setToken(response.credential);
    this.router.navigate(['/storyboard']);
  }
}
```

**Next.js Migration**:
```tsx
// app/login/page.tsx
'use client';
import { signIn } from 'next-auth/react';

export default function LoginPage() {
  return (
    <div>
      <button onClick={() => signIn('google')}>
        Sign in with Google
      </button>
    </div>
  );
}
```

### 3. StoryboardComponent (Main Container)

**File**: `components/storyboard/storyboard.component.ts`

**Purpose**: Main container with tab navigation for the workflow

**Tab Structure**:
1. **Brainstorm** - Story and scene ideation
2. **Scene Builder** - Image and video generation
3. **Post-Production** - Video assembly and editing

**Code Overview**:
```typescript
export class StoryboardComponent implements OnInit {
  selectedTabIndex = 0;
  currentStory: VideoStory;

  constructor(
    private communicationService: ComponentsCommunicationService,
    private storiesService: StoriesStorageService
  ) {}

  onTabChange(index: number) {
    this.selectedTabIndex = index;
    this.communicationService.notifyTabChange(index);
  }
}
```

**Template**:
```html
<mat-tab-group [(selectedIndex)]="selectedTabIndex"
               (selectedIndexChange)="onTabChange($event)">
  <mat-tab label="Brainstorm">
    <app-brainstorm></app-brainstorm>
  </mat-tab>
  <mat-tab label="Scene Builder">
    <app-scene-builder></app-scene-builder>
  </mat-tab>
  <mat-tab label="Post-Production">
    <app-post-video-production></app-post-video-production>
  </mat-tab>
</mat-tab-group>
```

**Next.js Migration**:
```tsx
// app/storyboard/page.tsx
'use client';
import { useState } from 'react';
import Tabs from '@mui/material/Tabs';
import Tab from '@mui/material/Tab';

export default function StoryboardPage() {
  const [tabIndex, setTabIndex] = useState(0);

  return (
    <div>
      <Tabs value={tabIndex} onChange={(e, val) => setTabIndex(val)}>
        <Tab label="Brainstorm" />
        <Tab label="Scene Builder" />
        <Tab label="Post-Production" />
      </Tabs>
      {tabIndex === 0 && <Brainstorm />}
      {tabIndex === 1 && <SceneBuilder />}
      {tabIndex === 2 && <PostProduction />}
    </div>
  );
}
```

### 4. BrainstormComponent

**File**: `components/brainstorm/brainstorm.component.ts`

**Purpose**: Story and scene ideation interface

**Key Features**:
- Creative brief input
- Brand guidelines upload
- Story generation (1-5 stories)
- Scene generation (3-10 scenes)
- Story selection
- Save/load functionality

**Main Methods**:
```typescript
export class BrainstormComponent {
  creativeBriefIdea: string = '';
  targetAudience: string = '';
  brandGuidelines: string = '';
  numStories: number = 3;
  numScenes: number = 5;
  generatedStories: StoryItem[] = [];

  generateStories() {
    const request: StoriesGenerationRequest = {
      num_stories: this.numStories,
      creative_brief_idea: this.creativeBriefIdea,
      target_audience: this.targetAudience,
      brand_guidelines: this.brandGuidelines,
      video_format: 'YouTube',
      num_scenes: this.numScenes
    };

    this.textGenerationService.generateStories(request)
      .subscribe(stories => {
        this.generatedStories = stories;
      });
  }

  selectStory(story: StoryItem) {
    // Convert to VideoStory and save
    this.storiesService.saveStory(userId, storyId, videoStory);
    this.communicationService.notifyStorySelected(videoStory);
  }
}
```

**UI Elements**:
- Text area for creative brief
- File uploader for brand guidelines
- Number selectors for stories and scenes
- "Generate Stories" button
- Story cards with selection

**Next.js Migration**:
```tsx
// components/Brainstorm.tsx
'use client';
import { useState } from 'react';
import { useTextGeneration } from '@/hooks/useTextGeneration';

export default function Brainstorm() {
  const [creativeBrief, setCreativeBrief] = useState('');
  const [numStories, setNumStories] = useState(3);
  const { generateStories, loading, stories } = useTextGeneration();

  const handleGenerate = async () => {
    await generateStories({
      creative_brief_idea: creativeBrief,
      num_stories: numStories,
      // ...
    });
  };

  return (
    <div>
      <textarea
        value={creativeBrief}
        onChange={(e) => setCreativeBrief(e.target.value)}
      />
      <button onClick={handleGenerate} disabled={loading}>
        Generate Stories
      </button>
      {stories.map(story => (
        <StoryCard key={story.id} story={story} />
      ))}
    </div>
  );
}
```

### 5. SceneBuilderComponent

**File**: `components/scene-builder/scene-builder.component.ts`

**Purpose**: Scene-by-scene image and video generation

**Key Features**:
- Scene list display
- Image generation per scene
- Video generation per scene
- Image/video settings configuration
- Reference image upload
- Frame extraction

**Main Methods**:
```typescript
export class SceneBuilderComponent {
  currentStory: VideoStory;
  selectedSceneIndex: number = 0;

  generateImagesForScene(sceneIndex: number) {
    const scene = this.currentStory.scenes[sceneIndex];
    const request: ImageGenerationRequest = {
      scenes: [{
        scene_num: scene.number,
        img_prompt: scene.imageGenerationSettings.prompt,
        creative_dir: this.buildCreativeDirection(scene)
      }]
    };

    this.imageGenerationService.generateImage(
      this.currentStory.id,
      request
    ).subscribe(response => {
      scene.imageGenerationSettings.generatedImages = response.images;
    });
  }

  generateVideoForScene(sceneIndex: number) {
    const scene = this.currentStory.scenes[sceneIndex];
    const request: VideoGenerationRequest = {
      video_segments: [{
        scene_id: scene.id,
        segment_number: scene.number,
        prompt: scene.videoGenerationSettings.prompt,
        seed_image: scene.imageGenerationSettings.selectedImageForVideo,
        duration_in_secs: scene.videoGenerationSettings.durationInSecs,
        // ...
      }]
    };

    this.videoGenerationService.generateVideosFromScenes(
      this.currentStory.id,
      request
    ).subscribe(response => {
      scene.videoGenerationSettings.generatedVideos = response.videos;
    });
  }
}
```

**UI Structure**:
- Scene list sidebar
- Selected scene details
- Image generation panel
- Video generation panel
- Settings dialogs

**Next.js Migration**:
```tsx
// components/SceneBuilder.tsx
'use client';
import { useState } from 'react';
import { useImageGeneration } from '@/hooks/useImageGeneration';
import { useVideoGeneration } from '@/hooks/useVideoGeneration';

export default function SceneBuilder({ story }: { story: VideoStory }) {
  const [selectedSceneIndex, setSelectedSceneIndex] = useState(0);
  const { generateImages } = useImageGeneration();
  const { generateVideo } = useVideoGeneration();

  const handleGenerateImages = async () => {
    const scene = story.scenes[selectedSceneIndex];
    await generateImages(story.id, scene);
  };

  return (
    <div className="flex">
      <SceneList
        scenes={story.scenes}
        selectedIndex={selectedSceneIndex}
        onSelect={setSelectedSceneIndex}
      />
      <div className="flex-1">
        <ImageGenerationPanel scene={story.scenes[selectedSceneIndex]} />
        <VideoGenerationPanel scene={story.scenes[selectedSceneIndex]} />
      </div>
    </div>
  );
}
```

### 6. PostVideoProductionComponent

**File**: `components/post-video-production/post-video-production.component.ts`

**Purpose**: Final video assembly and editing

**Key Features**:
- Video preview for all scenes
- Transition settings
- Logo overlay configuration
- Text overlay configuration
- Merge videos
- Download final video

**Main Methods**:
```typescript
export class PostVideoProductionComponent {
  currentStory: VideoStory;
  transitionType: Transition = Transition.X_FADE;
  transitionDuration: number = 1.0;

  mergeVideos() {
    const request: VideoGenerationRequest = {
      video_segments: this.currentStory.scenes.map((scene, index) => ({
        scene_id: scene.id,
        segment_number: index,
        prompt: scene.videoGenerationSettings.prompt,
        selected_video: scene.videoGenerationSettings.selectedVideo,
        transition: index < this.currentStory.scenes.length - 1
          ? this.transitionType
          : undefined
      }))
    };

    this.videoGenerationService.mergeVideos(
      this.currentStory.id,
      request
    ).subscribe(response => {
      this.currentStory.generatedVideos = response.videos;
    });
  }

  applyLogoOverlay() {
    // Apply logo to final video
  }

  applyTextOverlay() {
    // Apply text to final video
  }
}
```

**UI Elements**:
- Scene video previews
- Transition dropdown
- Logo upload and position selector
- Text input and styling
- "Merge Videos" button
- Final video preview
- Download button

**Next.js Migration**:
```tsx
// components/PostProduction.tsx
'use client';
import { useState } from 'react';

export default function PostProduction({ story }: { story: VideoStory }) {
  const [transitionType, setTransitionType] = useState('X_FADE');
  const { mergeVideos, loading } = useVideoGeneration();

  const handleMerge = async () => {
    await mergeVideos(story.id, {
      scenes: story.scenes,
      transitionType
    });
  };

  return (
    <div>
      <VideoPreviewList scenes={story.scenes} />
      <TransitionSettings
        value={transitionType}
        onChange={setTransitionType}
      />
      <button onClick={handleMerge} disabled={loading}>
        Merge Videos
      </button>
      <FinalVideoPreview videos={story.generatedVideos} />
    </div>
  );
}
```

### 7. StoriesListComponent

**File**: `components/stories-list/stories-list.component.ts`

**Purpose**: Story management and selection

**Key Features**:
- List all user stories
- Select story
- Delete story
- Create new story

**Main Methods**:
```typescript
export class StoriesListComponent implements OnInit {
  stories: VideoStory[] = [];
  userId: string;

  ngOnInit() {
    this.loadStories();
  }

  loadStories() {
    this.storiesService.listAllStories(this.userId)
      .subscribe(stories => {
        this.stories = stories;
      });
  }

  selectStory(story: VideoStory) {
    this.communicationService.notifyStorySelected(story);
  }

  deleteStory(storyId: string) {
    this.storiesService.removeStory(this.userId, storyId)
      .subscribe(() => {
        this.loadStories();
      });
  }
}
```

### 8-18. Supporting Components

**ImageSceneSettingsComponent**: Image generation settings UI
**VideoSceneSettingsComponent**: Video generation settings UI
**FileUploaderComponent**: File upload interface
**FrameExtractionComponent**: Extract frames from videos
**TransitionsSettingsDialogComponent**: Configure transitions
**SceneSettingsDialogComponent**: Edit scene details
**NewStoryDialogComponent**: Create new story dialog
**ConfirmDialogComponent**: Confirmation dialogs
**SnackbarComponent**: Toast notifications
**NavbarComponent**: Top navigation
**SidebarComponent**: Side navigation

## Services

### 1. AuthService

**File**: `services/auth/auth.service.ts`

**Purpose**: Handle Google OAuth authentication

**Key Methods**:
```typescript
export class AuthService {
  private tokenKey = 'auth_token';

  setToken(token: string): void {
    localStorage.setItem(this.tokenKey, token);
  }

  getToken(): string | null {
    return localStorage.getItem(this.tokenKey);
  }

  isAuthenticated(): boolean {
    return !!this.getToken();
  }

  logout(): void {
    localStorage.removeItem(this.tokenKey);
  }
}
```

**Next.js Migration**: Use NextAuth.js

### 2. TextGenerationService

**File**: `services/text-generation.service.ts`

**Purpose**: Text and prompt generation API calls

**Key Methods**:
```typescript
export class TextGenerationService {
  private apiUrl = environment.textGenerationApiURL;

  generateStories(request: StoriesGenerationRequest): Observable<StoryItem[]> {
    return this.http.post<StoryItem[]>(
      `${environment.proxyURL}/handleRequest`,
      {
        endpoint: `${this.apiUrl}/brainstorm_stories`,
        method: 'POST',
        body: request
      }
    );
  }

  generateScenes(request: ScenesGenerationRequest): Observable<SceneItem[]> {
    return this.http.post<SceneItem[]>(
      `${environment.proxyURL}/handleRequest`,
      {
        endpoint: `${this.apiUrl}/brainstorm_scenes`,
        method: 'POST',
        body: request
      }
    );
  }

  rewriteImagePrompt(scene: string, brand: string): Observable<string> {
    // ...
  }
}
```

**Next.js Migration**:
```typescript
// hooks/useTextGeneration.ts
export function useTextGeneration() {
  const [loading, setLoading] = useState(false);
  const [stories, setStories] = useState<StoryItem[]>([]);

  const generateStories = async (request: StoriesGenerationRequest) => {
    setLoading(true);
    try {
      const response = await fetch('/api/text-generation/brainstorm-stories', {
        method: 'POST',
        headers: { 'Content-Type': 'application/json' },
        body: JSON.stringify(request)
      });
      const data = await response.json();
      setStories(data);
    } finally {
      setLoading(false);
    }
  };

  return { generateStories, loading, stories };
}
```

### 3. ImageGenerationService

**File**: `services/image-generation.service.ts`

**Purpose**: Image generation API calls

**Key Methods**:
```typescript
export class ImageGenerationService {
  generateImage(
    storyId: string,
    request: ImageGenerationRequest
  ): Observable<ImageGenerationResponse[]> {
    return this.http.post<ImageGenerationResponse[]>(
      `${environment.proxyURL}/handleRequest`,
      {
        endpoint: `${this.apiUrl}/generate_image/${storyId}`,
        method: 'POST',
        body: request
      }
    );
  }

  uploadImage(storyId: string, imageData: FormData): Observable<UploadedFile> {
    // ...
  }
}
```

### 4. VideoGenerationService

**File**: `services/video-generation.service.ts`

**Purpose**: Video generation and editing API calls

**Key Methods**:
```typescript
export class VideoGenerationService {
  generateVideosFromScenes(
    storyId: string,
    request: VideoGenerationRequest
  ): Observable<VideoGenerationResponse[]> {
    // ...
  }

  mergeVideos(
    storyId: string,
    request: VideoGenerationRequest
  ): Observable<VideoGenerationResponse> {
    // ...
  }

  extractFrames(request: FrameExtractionRequest): Observable<ImageItem[]> {
    // ...
  }
}
```

### 5. StoriesStorageService

**File**: `services/stories-storage.service.ts`

**Purpose**: Story CRUD operations

**Key Methods**:
```typescript
export class StoriesStorageService {
  readStory(userId: string, storyId: string): Observable<VideoStory> {
    // ...
  }

  listAllStories(userId: string): Observable<VideoStory[]> {
    // ...
  }

  saveStory(userId: string, storyId: string, story: VideoStory): Observable<any> {
    // ...
  }

  removeStory(userId: string, storyId: string): Observable<any> {
    // ...
  }
}
```

### 6. ComponentsCommunicationService

**File**: `services/components-communication.service.ts`

**Purpose**: Inter-component communication via RxJS

**Implementation**:
```typescript
export class ComponentsCommunicationService {
  private tabChangeSubject = new Subject<number>();
  private storySelectedSubject = new Subject<VideoStory>();

  tabChange$ = this.tabChangeSubject.asObservable();
  storySelected$ = this.storySelectedSubject.asObservable();

  notifyTabChange(tabIndex: number): void {
    this.tabChangeSubject.next(tabIndex);
  }

  notifyStorySelected(story: VideoStory): void {
    this.storySelectedSubject.next(story);
  }
}
```

**Next.js Migration**: Use React Context or state management library

```typescript
// context/StoryContext.tsx
const StoryContext = createContext<StoryContextType | null>(null);

export function StoryProvider({ children }: { children: React.ReactNode }) {
  const [currentStory, setCurrentStory] = useState<VideoStory | null>(null);
  const [tabIndex, setTabIndex] = useState(0);

  return (
    <StoryContext.Provider value={{ currentStory, setCurrentStory, tabIndex, setTabIndex }}>
      {children}
    </StoryContext.Provider>
  );
}
```

## Routing

**File**: `app.routes.ts`

```typescript
export const routes: Routes = [
  {
    path: 'login',
    component: LoginComponent,
    canActivate: [AuthGuardLogInService]
  },
  {
    path: 'storyboard',
    component: StoryboardComponent,
    canActivate: [AuthGuardStoryboardService]
  },
  {
    path: '',
    redirectTo: '/storyboard',
    pathMatch: 'full'
  },
  {
    path: '**',
    redirectTo: '/storyboard'
  }
];
```

**Next.js Migration**:
```
app/
├── page.tsx                  # Redirect to /storyboard
├── login/
│   └── page.tsx
├── storyboard/
│   └── page.tsx
└── layout.tsx
```

## Styling

**Material Theme**: Angular Material with rose-red theme

```typescript
// app.config.ts
provideAnimationsAsync(),
importProvidersFrom(MatSidenavModule, MatTabsModule, MatButtonModule, ...)
```

**Next.js Migration**: Use MUI (Material-UI for React)

```tsx
// app/layout.tsx
import { ThemeProvider, createTheme } from '@mui/material/styles';

const theme = createTheme({
  palette: {
    primary: {
      main: '#e91e63', // Rose-red
    },
  },
});

export default function RootLayout({ children }) {
  return (
    <ThemeProvider theme={theme}>
      {children}
    </ThemeProvider>
  );
}
```

## Node.js Proxy Server

**File**: `server/server.js`

**Purpose**: Authentication proxy between frontend and backend

**Key Features**:
- Add authentication tokens to requests
- Forward requests to FastAPI backend
- Handle file uploads

**Implementation**:
```javascript
const express = require('express');
const { OAuth2Client } = require('google-auth-library');

app.post('/api/handleRequest', async (req, res) => {
  const { endpoint, method, body } = req.body;
  const token = req.headers.authorization;

  // Verify token
  const ticket = await client.verifyIdToken({
    idToken: token,
    audience: CLIENT_ID
  });

  // Forward to backend
  const response = await fetch(endpoint, {
    method: method,
    headers: {
      'Authorization': `Bearer ${token}`,
      'Content-Type': 'application/json'
    },
    body: JSON.stringify(body)
  });

  const data = await response.json();
  res.json(data);
});
```

**Next.js Migration**: Use Next.js API Routes

```typescript
// app/api/[...proxy]/route.ts
import { getServerSession } from 'next-auth';

export async function POST(request: Request) {
  const session = await getServerSession();
  if (!session) {
    return new Response('Unauthorized', { status: 401 });
  }

  const { endpoint, method, body } = await request.json();

  const response = await fetch(endpoint, {
    method,
    headers: {
      'Authorization': `Bearer ${session.accessToken}`,
      'Content-Type': 'application/json'
    },
    body: JSON.stringify(body)
  });

  const data = await response.json();
  return Response.json(data);
}
```

## Migration Checklist

### Components
- [ ] Port AppComponent to layout.tsx
- [ ] Port LoginComponent to login/page.tsx
- [ ] Port StoryboardComponent to storyboard/page.tsx
- [ ] Port BrainstormComponent
- [ ] Port SceneBuilderComponent
- [ ] Port PostVideoProductionComponent
- [ ] Port all 12 supporting components

### Services → Hooks/Context
- [ ] Replace AuthService with NextAuth.js
- [ ] Convert TextGenerationService to useTextGeneration hook
- [ ] Convert ImageGenerationService to useImageGeneration hook
- [ ] Convert VideoGenerationService to useVideoGeneration hook
- [ ] Convert StoriesStorageService to useStories hook
- [ ] Replace ComponentsCommunicationService with React Context

### State Management
- [ ] Replace RxJS Subjects with React state/context
- [ ] Implement global state management (Context/Redux/Zustand)

### Routing
- [ ] Set up Next.js App Router
- [ ] Implement route guards with middleware

### Styling
- [ ] Set up MUI or alternative component library
- [ ] Port custom CSS
- [ ] Maintain visual consistency

### API Integration
- [ ] Create Next.js API routes for proxy
- [ ] Implement authentication middleware
- [ ] Handle file uploads

---

**Next**: See DATA_MODELS.md for complete data model specifications
