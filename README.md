# CPSMU Monitoring

A real-time system and application monitoring solution built with Node.js and TypeScript.

## Overview

CPSMU Monitoring is a comprehensive monitoring system designed to track system metrics, application performance, and send alerts when thresholds are exceeded.

### Features

- 📊 **Real-time Metrics Collection** - CPU, memory, disk, and network monitoring
- 🚨 **Intelligent Alerting** - Configurable thresholds and notifications
- 📈 **Historical Data** - Track metrics over time
- 🔌 **RESTful API** - Easy integration with other systems
- 📝 **Comprehensive Logging** - Detailed logs for debugging and auditing
- 🏗️ **Modular Architecture** - Easy to extend and customize

## Tech Stack

- **Runtime**: Node.js
- **Language**: TypeScript
- **Framework**: Express.js
- **Logging**: Winston
- **Testing**: Jest
- **Linting**: ESLint

## Prerequisites

- Node.js >= 16.x
- npm or yarn
- Git

## Installation

1. **Clone the repository**
   ```bash
   git clone https://github.com/ashtimas87/CPSMU-Monitoring.git
   cd CPSMU-Monitoring
   ```

2. **Install dependencies**
   ```bash
   npm install
   ```

3. **Configure environment**
   ```bash
   cp .env.example .env
   ```

4. **Build the project**
   ```bash
   npm run build
   ```

## Usage

### Development Mode
```bash
npm run dev
```

### Production Mode
```bash
npm run build
npm start
```

### Watch Mode (for development)
```bash
npm run watch
```

## Project Structure

```
├── src/
│   ├── index.ts              # Application entry point
│   ├── config/               # Configuration files
│   ├── monitors/             # Monitoring modules
│   ├── alerts/               # Alert handling
│   ├── api/                  # API routes and handlers
│   ├── services/             # Business logic
│   ├── utils/                # Utility functions
│   └── types/                # TypeScript type definitions
├── tests/                    # Test files
├── dist/                     # Compiled JavaScript (generated)
├── package.json              # Project dependencies
├── tsconfig.json             # TypeScript configuration
├── .eslintrc.json            # ESLint configuration
├── .env.example              # Environment variables template
├── .gitignore                # Git ignore rules
├── README.md                 # This file
└── LICENSE                   # License file
```

## API Endpoints

### Get Current Metrics
```
GET /api/metrics/current
```

### Get Historical Metrics
```
GET /api/metrics/history?hours=24
```

### Get System Health
```
GET /api/health
```

### Configure Alerts
```
POST /api/alerts/config
```

## Configuration

Edit `.env` file to customize:

- `PORT` - Server port (default: 3000)
- `MONITORING_INTERVAL` - Metrics collection interval in ms (default: 5000)
- `ALERT_THRESHOLD_CPU` - CPU threshold percentage (default: 80)
- `ALERT_THRESHOLD_MEMORY` - Memory threshold percentage (default: 85)
- `ALERT_THRESHOLD_DISK` - Disk threshold percentage (default: 90)

## Development

### Running Tests
```bash
npm test
```

### Running Tests with Coverage
```bash
npm run test:coverage
```

### Linting Code
```bash
npm run lint
```

### Fix Linting Issues
```bash
npm run lint:fix
```

## Contributing

1. Create a feature branch
2. Commit your changes
3. Push to the branch
4. Open a Pull Request

## Roadmap

- [ ] Database integration for historical data
- [ ] Web dashboard UI
- [ ] Email alert notifications
- [ ] Slack integration
- [ ] Custom metric collectors
- [ ] Performance optimization
- [ ] Docker support
- [ ] Kubernetes deployment

## License

MIT

## Support

For issues and questions, please open an issue on GitHub.

---

**Made with ❤️ by ashtimas87**