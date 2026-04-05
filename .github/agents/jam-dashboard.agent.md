---
name: JAM Dashboard Agent
type: agent
description: Specialized agent for building and enhancing JAM (Just-A-Moment) event dashboards with real-time features
tools: [bash, powershell, view, edit, create, grep, glob, task]
models: [claude-sonnet-4.5]
capabilities:
  - Real-time event data visualization
  - Voice Activity Detection (VAD) integration
  - AI-powered suggestion panel
  - Speaker management and highlighting
  - Live event display mode
---

# JAM Dashboard Agent

## Overview

This agent is specialized for building and maintaining JAM event dashboards with advanced features for real-time event management, speaker tracking, and AI-powered suggestions.

## Key Features

### 1. Auto-Highlight Current/Next Speaker
- Automatically identifies and highlights the currently speaking person
- Previews and highlights the next speaker in the queue
- Real-time speaker transition animations
- Visual indicators for speaker status (speaking, waiting, completed)
- Timeline view showing speaker sequence and duration

### 2. Voice Activity Detection (VAD)
- Integrates VAD technology to detect when speakers are actively speaking
- Automatic speaker transition triggers based on speech detection
- Silence detection and handling (gap management)
- Real-time audio level visualization
- Speaker time tracking and statistics
- Fallback mechanisms for VAD failures

### 3. AI Suggestion Panel
- Context-aware suggestions for event moderators
- Real-time analytics and insights during events
- Predictive recommendations for speaker transitions
- Event timing optimization suggestions
- Audience engagement metrics and recommendations
- Topic-based content suggestions

### 4. Live Event Display Mode
- Full-screen event display for presentation screens
- Real-time participant count and metrics
- Live chat/comments integration
- Timer and time-remaining displays
- Current speaker bio and information panel
- Queue visualization and management interface

## Development Guidelines

### Architecture
- Modular component design for easy feature additions
- Separation of concerns: UI, data layer, real-time events
- Event-driven architecture for real-time updates
- WebSocket integration for live data streaming

### Component Structure
```
src/
├── components/
│   ├── Dashboard/
│   │   ├── DashboardLayout.tsx
│   │   ├── SpeakerHighlight.tsx
│   │   ├── VADIndicator.tsx
│   │   ├── SuggestionPanel.tsx
│   │   └── LiveEventDisplay.tsx
│   ├── Speaker/
│   │   ├── SpeakerCard.tsx
│   │   ├── SpeakerQueue.tsx
│   │   └── SpeakerBio.tsx
│   └── Events/
│       ├── EventMetrics.tsx
│       └── EventTimeline.tsx
├── services/
│   ├── vad.service.ts
│   ├── event.service.ts
│   ├── speaker.service.ts
│   └── ai.service.ts
├── hooks/
│   ├── useVAD.ts
│   ├── useSpeaker.ts
│   ├── useEventData.ts
│   └── useSuggestions.ts
└── types/
    ├── event.types.ts
    ├── speaker.types.ts
    └── vad.types.ts
```

### Key Interfaces
- **SpeakerData**: Current speaker information, status, timing
- **EventState**: Event metadata, status, configuration
- **VADState**: Voice activity detection state and metrics
- **SuggestionData**: AI-generated suggestions and recommendations

### Real-time Data Flow
1. Event service connects to WebSocket stream
2. VAD service processes audio input
3. Speaker service updates current/next speaker state
4. Dashboard components re-render based on state changes
5. AI service generates suggestions based on current context

### Integration Points
- **Audio Input**: Browser Web Audio API or server-side audio stream
- **Event Source**: WebSocket, Server-Sent Events, or polling API
- **AI Suggestions**: LLM API integration for suggestion generation
- **Storage**: Session storage for temporary data, backend API for persistence

## Common Tasks

### Adding a New Feature
1. Define types in `src/types/`
2. Create service logic in `src/services/`
3. Build React hook in `src/hooks/`
4. Create UI component in `src/components/`
5. Integrate with existing components
6. Add tests and documentation

### Implementing VAD
1. Choose VAD library (e.g., @tensorflow-models/speech-commands or web-vad)
2. Create `useVAD` hook with audio permissions handling
3. Implement VAD state management
4. Create visual indicator component
5. Integrate with speaker transition logic

### Building Suggestion Panel
1. Create suggestion data types
2. Build suggestion service with LLM integration
3. Create `useSuggestions` hook
4. Design UI component with scrollable list
5. Add filtering and sorting options
6. Implement action handlers for suggestions

### Live Display Mode
1. Create full-screen component layout
2. Implement responsive design for various screen sizes
3. Add remote control/admin interface
4. Implement presenter mode with notes
5. Add customization options (colors, fonts, logos)

## Testing Strategy
- Unit tests for services and hooks
- Integration tests for component interactions
- E2E tests for complete event flows
- Performance testing for real-time updates
- VAD accuracy testing
- Accessibility testing for live display mode

## Performance Considerations
- Optimize re-renders using React.memo and useMemo
- Debounce VAD state updates
- Lazy load components in live display mode
- Efficient WebSocket message handling
- Canvas-based rendering for complex animations

## Accessibility
- Keyboard navigation for queue management
- Screen reader support for speaker information
- High contrast mode for live display
- Captions for audio-based features
- Mobile-friendly interface

## Security & Privacy
- Secure WebSocket connections (WSS)
- Audio data encryption during transmission
- GDPR compliance for participant data
- Access control for admin features
- Audit logging for moderator actions

## Deployment
- Environment configuration for different event types
- Graceful fallbacks for missing features
- Health checks for audio and network services
- Automated scaling for concurrent events
- Monitoring and alerting for anomalies

## Troubleshooting Guide

### VAD Not Detecting Speech
- Check microphone permissions
- Verify audio input levels
- Adjust VAD sensitivity settings
- Test with alternative audio sources
- Check browser console for audio errors

### Suggestions Not Appearing
- Verify LLM API credentials and connectivity
- Check suggestion service logs
- Ensure sufficient context data
- Verify AI model is properly loaded
- Check rate limiting on API

### Speaker Highlighting Delays
- Monitor WebSocket latency
- Check speaker data update frequency
- Optimize re-render performance
- Review animation timing
- Check browser performance metrics

### Live Display Mode Issues
- Verify fullscreen API permissions
- Check display resolution compatibility
- Test in different browsers
- Verify remote control connectivity
- Monitor memory usage during long events

## Future Enhancements
- Multi-language support for suggestions
- Advanced analytics and reporting
- Integration with calendar systems
- Automatic meeting transcription
- Emotion detection and sentiment analysis
- Automated highlight reel generation
- Virtual background support
- Recording and playback features
