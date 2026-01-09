# HELP 119 Mobile Application

**Official KREKI Emergency Response Mobile Application**

---

## Overview

HELP 119 is the **official mobile application** of KREKI (Komunitas Relawan Emergensi Kesehatan Indonesia) that connects victims of medical emergencies with nearby trained volunteers.

## License

**Proprietary - Source Available**

This is KREKI proprietary software. The source code is viewable for learning purposes, but commercial use or deployment requires a license agreement.

## License Terms

- **Free Use**: Non-profit healthcare organizations in Indonesia (with agreement)
- **Commercial License**: Required for for-profit entities
- **Source Viewable**: Anyone can view the code
- **Modifications**: Must be contributed back to KREKI

For licensing inquiries, contact: licensing@kreki.or.id

## Application Features

### For Victims/Public

- **Panic Button**: One-tap emergency alert
- **GPS Location**: Automatic location detection
- **Real-time Tracking**: Watch volunteer response in real-time
- **Emergency History**: View past emergency reports
- **Volunteer Chat**: Communicate with responding volunteers

### For Volunteers

- **Alert Notifications**: Receive emergency alerts nearby
- **Accept/Decline**: Choose to respond based on availability
- **Navigation**: Get directions to emergency location
- **Status Updates**: Mark en route, on scene, completed
- **Performance Tracking**: View response statistics and achievements

### For Admins

- **Emergency Monitoring**: Live dashboard of active emergencies
- **Volunteer Management**: View volunteer availability and location
- **Analytics**: Response time, success rate metrics
- **Broadcast Alerts**: Send emergency broadcasts to volunteers

## Technology Stack

### Frontend

- **Framework**: React Native 0.73+
- **State Management**: Redux Toolkit
- **Navigation**: React Navigation 6
- **Maps**: Google Maps SDK
- **Push Notifications**: Firebase Cloud Messaging

### Backend Integration

- **API**: RESTful API (OpenAPI 3.0 compliant)
- **Authentication**: OAuth 2.0 with PKCE
- **Real-time**: WebSocket connections
- **Offline Support**: Local-first architecture with sync

## Installation

### Development Setup

```bash
# Prerequisites
node >= 18.0.0
npm >= 9.0.0

# Clone repository
git clone https://github.com/kreki-indonesia/help-119-mobile.git
cd help-119-mobile

# Install dependencies
npm install

# iOS (requires macOS)
cd ios && pod install && cd ..

# Configure environment
cp .env.example .env
# Edit .env with your API keys

# Run development server
npm run android    # Android
npm run ios        # iOS
```

### Environment Variables

```env
# API Configuration
EXPO_PUBLIC_API_URL=https://api.kreki.id/v2
EXPO_PUBLIC_WS_URL=wss://api.kreki.id/ws

# Authentication
EXPO_PUBLIC_AUTH_CLIENT_ID=your-client-id
EXPO_PUBLIC_AUTH_REDIRECT_URI=kreki-help119://auth

# Google Maps
EXPO_PUBLIC_GOOGLE_MAPS_API_KEY=your-google-maps-key

# Firebase
EXPO_PUBLIC_FIREBASE_API_KEY=your-firebase-api-key
EXPO_PUBLIC_FIREBASE_PROJECT_ID=kreki-help119

# Sentry (Error tracking)
EXPO_PUBLIC_SENTRY_DSN=your-sentry-dsn
```

## Build and Deployment

### Development Build

```bash
# Build for development
npm run android --variant=devDebug
npm run ios --configuration=Debug
```

### Production Build

```bash
# Android
eas build --platform android

# iOS
eas build --platform ios
```

### Deployment

KREKI deploys via:
- **Google Play Store**: Public release
- **Apple App Store**: Public release
- **Internal Distribution**: For testing and pilot partners

## Project Structure

```
help-119-mobile/
├── src/
│   ├── components/          # React components
│   │   ├── common/          # Shared components
│   │   ├── victim/          # Victim-facing screens
│   │   ├── volunteer/       # Volunteer screens
│   │   └── admin/           # Admin dashboard
│   ├── screens/             # Screen components
│   ├── navigation/         # Navigation configuration
│   ├── services/           # API services
│   ├── store/              # Redux store
│   ├── hooks/              # Custom hooks
│   ├── utils/              # Utility functions
│   └── assets/             # Images, fonts, etc.
├── android/                # Android native code
├── ios/                    # iOS native code
├── __tests__/              # Test files
├── App.tsx                 # App entry point
├── app.json                # Expo app config
└── package.json            # Dependencies
```

## Development Guidelines

### Code Style

- **Language**: TypeScript
- **Style Guide**: Airbnb JavaScript Style Guide
- **Linting**: ESLint with Airbnb config
- **Formatting**: Prettier

### Git Workflow

1. Create feature branch from `develop`
2. Make changes with clear commit messages
3. Create Pull Request to `develop`
4. Code review required
5. Merge after approval

### Commit Message Format

```
<type>(<scope>): <subject>

<body>

<footer>
```

**Types**:
- `feat`: New feature
- `fix`: Bug fix
- `docs`: Documentation
- `style`: Code style changes
- `refactor`: Code refactoring
- `test`: Adding tests
- `chore`: Maintenance tasks

**Example**:
```
feat(emergency): add photo attachment to emergency report

Allow users to attach photos when reporting emergencies to provide
additional context to volunteers.

Closes #123
```

## Testing

### Unit Tests

```bash
npm run test
```

### E2E Tests

```bash
npm run test:e2e
```

### Test Coverage

Target coverage: >80%

## Documentation

### User Documentation

- **User Guide**: https://help.kreki.id/user-guide
- **Volunteer Guide**: https://help.kreki.id/volunteer-guide
- **Admin Guide**: https://help.kreki.id/admin-guide

### Developer Documentation

- **Architecture**: https://docs.kreki.id/mobile-architecture
- **API Reference**: https://api.kreki.id/mobile
- **Contributing**: https://github.com/kreki-indonesia/help-119-mobile/blob/main/CONTRIBUTING.md

## Support

### For Users
- **Help Center**: https://help.kreki.id
- **Email**: support@kreki.or.id
- **WhatsApp**: +62 812-3456-7890

### For Developers
- **GitHub Issues**: https://github.com/kreki-indonesia/help-119-mobile/issues
- **GitHub Discussions**: https://github.com/kreki-indonesia/help-119-mobile/discussions
- **Email**: dev-support@kreki.or.id

## Contributing

We welcome contributions from the community!

### How to Contribute

1. Fork this repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'feat: add amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Create a Pull Request

### Contributor License Agreement (CLA)

All contributors must sign the KREKI CLA. See [CLA.md](CLA.md) for details.

## Roadmap

### Version 2.1 (Q2 2025)
- [ ] Video call support between victim and volunteer
- [ ] AI-assisted triage
- [ ] Offline mode improvements
- [ ] Multi-language support (English, Bahasa Indonesia)

### Version 3.0 (Q4 2025)
- [ ] Integration with telemedicine providers
- [ ] Hospital bed availability
- [ ] Ambulance tracking
- [ ] Wearable device integration

## Changelog

See [CHANGELOG.md](CHANGELOG.md) for version history.

## Acknowledgments

- **KREKI Volunteers**: For providing feedback and testing
- **Kemenkes**: For guidance and regulatory alignment
- **PSC 119**: For partnership and collaboration
- **Open Source Community**: For invaluable tools and libraries

## Citation

If you use HELP 119 in your research or publication, please cite:

```bibtex
@misc{help119-mobile-2025,
  title={HELP 119 Mobile Application},
  author={{KREKI Development Team}},
  year={2025},
  publisher={Komunitas Relawan Emergensi Kesehatan Indonesia},
  url={https://github.com/kreki-indonesia/help-119-mobile}
}
```

## License

```
KREKI Source Available License (KSAL)

Copyright (c) 2025 Komunitas Relawan Emergensi Kesehatan Indonesia (KREKI)

Redistribution and use in source and binary forms, with or without
modification, are permitted provided that the following conditions are met:

1. Redistributions of source code must retain the above copyright notice,
   this list of conditions and the following disclaimer.

2. Redistributions in binary form must reproduce the above copyright notice,
   this list of conditions and the following disclaimer in the documentation
   and/or other materials provided with the distribution.

3. Neither the name of KREKI nor the names of its contributors may be used
   to endorse or promote products derived from this software without specific
   prior written permission.

4. Commercial use or deployment requires a license agreement from KREKI.
   Contact: licensing@kreki.or.id

THIS SOFTWARE IS PROVIDED BY THE COPYRIGHT HOLDERS AND CONTRIBUTORS "AS IS"
AND ANY EXPRESS OR IMPLIED WARRANTIES, INCLUDING, BUT NOT LIMITED TO, THE IMPLIED
WARRANTIES OF MERCHANTABILITY AND FITNESS FOR A PARTICULAR PURPOSE ARE
DISCLAIMED. IN NO EVENT SHALL THE COPYRIGHT OWNER OR CONTRIBUTORS BE LIABLE
FOR ANY DIRECT, INDIRECT, INCIDENTAL, SPECIAL, EXEMPLARY, OR CONSEQUENTIAL
DAMAGES (INCLUDING, BUT NOT LIMITED TO, PROCUREMENT OF SUBSTITUTE GOODS OR
SERVICES; LOSS OF USE, DATA, OR PROFITS; OR BUSINESS INTERRUPTION) HOWEVER CAUSED
AND ON ANY THEORY OF LIABILITY, WHETHER IN CONTRACT, STRICT LIABILITY, OR TORT
(INCLUDING NEGLIGENCE OR OTHERWISE) ARISING IN ANY WAY OUT OF THE USE OF THIS
SOFTWARE, EVEN IF ADVISED OF THE POSSIBILITY OF SUCH DAMAGE.
```

---

**Official Website**: https://kreki.or.id

**Application Download**: https://help.kreki.id/download

**Repository**: https://github.com/kreki-indonesia/help-119-mobile

**License**: https://kreki.or.id/license
