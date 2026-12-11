# *StudyStream*

**The smartest way to turn watch-time into study-time.**

<table>
<tr>
<td width="45%" valign="top">
<img src="images/3.webp" width="100%" alt="StudyStream Homepage">
</td>
<td width="55%" valign="top">
<h3>Project Overview</h3>
StudyStream is an AI-powered learning platform that transforms YouTube videos, audio recordings, and video files into transcripts, summaries, and structured study notes.

The platform simplifies the process of converting educational media into reusable learning resources.

<p><a href="https://study-stream-rho.vercel.app/">Explore StudyStream</a></p>
</td>
</tr>
</table>

## Project at a Glance

| Category | Details |
|---|---|
| Development | Independent, end-to-end |
| Industry | Education Technology |
| Application Type | Full-Stack AI Application |
| Target Users | Students and Independent Learners |
| Generative AI | NVIDIA Nemotron 3.5 Lightning |
| Speech Recognition | NVIDIA Whisper and Riva |
| Project Focus | AI Integration, Solution Architecture, Product Development |

## Problem Statement

Students frequently rely on recorded lectures, educational videos, and online learning resources. However, extracting useful information from lengthy recordings can be time-consuming.

Common challenges include:

- Extensive manual note-taking
- Difficulty locating important information
- Limited accessibility of recorded content
- Switching between transcription and summarization tools
- Organizing learning materials for revision

StudyStream addresses these challenges through a centralized AI-powered learning workspace.

## My Role and Responsibilities

I independently designed and developed StudyStream, managing the complete product and technical development lifecycle.

My responsibilities included:

- Problem identification and product conceptualization
- Requirements definition and feature prioritization
- Solution architecture and technology selection
- User interface and experience design
- Frontend and backend development
- Generative AI and speech recognition integration
- Media processing and REST API development
- Deployment and technical documentation

## Product Objectives

- Reduce the effort required to create study materials.
- Transform unstructured media into organized learning resources.
- Support multiple media input options.
- Simplify access to AI-powered educational tools.
- Enable reusable and downloadable learning materials.

## Key Features

### 1. Flexible Media Input

The platform supports multiple input methods:

- YouTube video URLs
- Audio file uploads
- Video file uploads
- Audio extraction and format conversion
- Input validation

FFmpeg and yt-dlp support media extraction and preparation for speech recognition.

### 2. AI-Powered Transcription

<table>
<tr>
<td width="45%" valign="top">
<img src="images/transcription.png" width="100%" alt="Transcript Generation">
</td>
<td width="55%" valign="top">
<h3>Automated Speech Recognition</h3>
NVIDIA Whisper and Riva support the conversion of spoken content into readable transcripts.

The interface includes a custom loading animation that provides visual feedback while the application processes media.
</td>
</tr>
</table>

This functionality is designed to make recorded educational content more accessible and reduce the need for manual transcription.

### 3. Intelligent Summarization

<table>
<tr>
<td width="45%" valign="top">
<img src="images/4.webp" width="100%" alt="AI-Generated Summary">
</td>
<td width="55%" valign="top">
<h3>AI-Generated Summaries</h3>
NVIDIA Nemotron 3.5 Lightning processes transcript content to generate concise summaries.

<ul>
<li>Extraction of key concepts</li>
<li>Condensed explanations</li>
<li>Organized information</li>
<li>Downloadable results</li>
</ul>
</td>
</tr>
</table>

The feature helps users identify important information without manually reviewing an entire recording.

### 4. Structured Study Notes

<table>
<tr>
<td width="45%" valign="top">
<img src="images/2.webp" width="100%" alt="AI-Generated Study Notes">
</td>
<td width="55%" valign="top">
<h3>Organized Learning Resources</h3>
The generative AI model transforms transcript content into structured study materials.

<ul>
<li>Key definitions</li>
<li>Concept explanations</li>
<li>Important takeaways</li>
<li>Comparative information</li>
<li>Revision-friendly content</li>
</ul>
</td>
</tr>
</table>

Study notes are designed to support independent learning, revision, and knowledge retention.

### 5. Content Export

Users can retain generated learning materials through:

- One-click copying
- Plain text (.txt) downloads
- PDF (.pdf) downloads

These options support offline learning and integration with existing study workflows.

## Solution Architecture

The following diagram represents the high-level application architecture and AI processing workflow.

```mermaid
flowchart TD
    A[User] --> B[Next.js Frontend]
    B --> C[Flask REST API]
    C --> D{Media Input}

    D -->|YouTube URL| E[yt-dlp and Transcript Extraction]
    D -->|Audio or Video Upload| F[FFmpeg Media Processing]

    E --> G[Transcript Processing]
    E --> F
    F --> H[NVIDIA Whisper and Riva]
    H --> G

    G --> I[NVIDIA Nemotron 3.5 Lightning]

    I --> J[AI Summary]
    I --> K[Structured Study Notes]

    G --> L[Results Interface]
    J --> L
    K --> L

    L --> M[Copy Content]
    L --> N[PDF and TXT Export]
```

## Technology Stack

| Layer | Technology |
|---|---|
| Frontend | Next.js, React |
| Programming Language | TypeScript |
| Interface Styling | Tailwind CSS |
| Backend | Python 3.12, Flask |
| Communication | REST APIs |
| Generative AI | NVIDIA Nemotron 3.5 Lightning |
| Speech Recognition | NVIDIA Whisper and Riva |
| Media Processing | FFmpeg, yt-dlp |
| Frontend Hosting | Vercel |
| Version Control | Git and GitHub |

## Architectural Decisions and Trade-offs

| Design Decision | Benefit | Consideration |
|---|---|---|
| Separate frontend and backend | Clear separation of responsibilities | Requires coordination between services |
| Next.js and TypeScript | Maintainable, type-safe frontend | Framework-specific maintenance |
| Flask and Python | Flexible AI and media processing integration | Backend infrastructure requirements |
| NVIDIA Nemotron | Automated content generation | Model accuracy and service availability |
| Whisper and Riva | Automated speech recognition | Accuracy depends on recording quality |
| FFmpeg and yt-dlp | Flexible media processing | Media availability and format limitations |
| Multiple export formats | Supports different learning workflows | Output formatting requires validation |
| Custom loading states | Provides feedback during processing | Does not reduce actual processing time |

## Product Delivery

The project covered the following development activities:

1. Problem identification and requirements definition
2. Feature planning and prioritization
3. Solution architecture and technology selection
4. User interface development
5. Media processing implementation
6. Speech recognition integration
7. Generative AI integration
8. Export functionality
9. Deployment and refinement

## Business and User Value

| Area | Intended Benefit |
|---|---|
| Learning Efficiency | Reduced manual note-taking |
| Productivity | Faster extraction of important information |
| Accessibility | Written transcripts of spoken content |
| Convenience | Centralized learning workspace |
| Flexibility | Multiple media inputs and export formats |
| User Experience | Simplified interaction with AI-powered tools |
| Maintainability | Separation of application and processing layers |

Quantitative improvements remain to be measured through user testing and adoption.

## Limitations

- Transcription accuracy depends on recording quality.
- AI-generated content may require manual review.
- YouTube processing depends on content availability.
- Processing time varies according to media length.
- AI functionality depends on external service availability.
- Users should only process media they have permission to access.

## Future Considerations

- Interactive quizzes and flashcard generation
- Multilingual transcription
- Personalized study recommendations
- Timestamp-based transcript navigation
- Learning progress tracking
- Media processing optimization
- Improved AI-generated content formatting
- User feedback and adoption analysis

## Author

**Mahek Patel**

Independent Product Developer

M.S. Information Technology Management — Northwest University

Focus Areas: Solutions Architecture, Technical Program Management, Product Management and AI Integration.

[Portfolio](https://mehekp.com/) |
[LinkedIn](https://www.linkedin.com/in/mehek-p/) |
[GitHub](https://github.com/mehek1708)
