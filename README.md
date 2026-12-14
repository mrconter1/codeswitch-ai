# CodeSwitch AI 🔄

[![Go Version](https://img.shields.io/github/go-mod/go-version/mrconter1/codeswitch-ai)](https://go.dev/)
[![License](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)

A sophisticated code-switching service that intelligently mixes languages in text while maintaining natural readability and grammar. Currently supports English ↔ Swedish code-switching with customizable mixing ratios.

## 🌟 Features

- **Intelligent Code-Switching**: Uses frequency analysis and AI to create natural language mixing
- **Customizable Mix Ratio**: Control how much of each language appears in the output
- **Natural Grammar**: Maintains grammatical correctness across language boundaries
- **Frequency-Based Word Selection**: Uses Zipf's law and real language frequency data
- **Caching**: Built-in Redis caching for efficient repeated processing
- **Kubernetes Ready**: Full deployment configuration included

## 🚀 Quick Start

### Prerequisites

- Go 1.23+
- Docker Desktop
- Claude API key from Anthropic

### Local Development (Windows)

`scripts/setup.bat` does the whole local setup: it installs kubectl and minikube with winget if missing, starts minikube, builds the Docker image inside minikube, creates the `codeswitch` namespace and the API key secret, applies the manifests and waits for the pods.

```bash
git clone https://github.com/mrconter1/codeswitch-ai.git
cd codeswitch-ai
scripts\setup.bat your-claude-api-key
```

Then test it:

```bash
kubectl port-forward -n codeswitch service/gateway 8080:8080
go run cmd/test/main.go -title="Albert_Einstein" -percent=50
```

The RabbitMQ dashboard is available with `kubectl port-forward -n codeswitch service/rabbitmq-service 15672:15672` at http://localhost:15672.

## 🏗️ Architecture

### Components

```
├── api/                      # Request and response types
├── cmd/
│   ├── gateway/              # HTTP entry point, POST /codeswitch
│   ├── processor/            # Paragraph workers that call Claude
│   ├── frequency-calculator/ # Word frequency lists and percentages
│   ├── result-collector/     # Assembles the processed article
│   ├── main.go               # Earlier single-binary version
│   └── test/                 # Test client
├── internal/                 # gateway and processor logic
├── pkg/
│   ├── cache/                # Redis cache
│   ├── claude/               # Claude API client
│   ├── messagebroker/        # RabbitMQ
│   └── ratelimit/            # Redis rate limiter
├── k8s/                      # Kubernetes manifests (Redis, RabbitMQ, services)
├── docs/architecture.mmd     # Mermaid architecture diagram
└── scripts/setup.bat         # Local setup on minikube
```


## 📝 Process Flow & Pod Architecture

```typescript
// Single Fetcher Pod
// - Simple caching layer
// - Rare GitHub fetches
// - No computation
function getFullList(language: string): string[] {
  return cachedOrFetch()  // Redis + GitHub fallback
}

// Multiple Calculator Pods
// - Handles all percentage calculations
// - Horizontally scalable
// - More computation heavy
function getWordsForPercentage(sourceLang: string, percent: number): string[] {
  // Using Zipf's law: word frequency is inversely proportional to rank
  // Example coverage:
  // - Top ~135 words = ~50% of typical text
  // - Top ~2000 words = ~80% of typical text
  // - Top ~4000 words = ~90% of typical text
  
  fullList = getFullList(sourceLang)  // Single source
  return calculateAndCache(fullList, percent)  // Redis caching
}

// Main service flow
function returnPartiallyCodeSwitchedWikipediaArticle(title, sourceLang, targetLang, percent) {
  // Ingress Gateway Pod
  validateAndParseRequest()

  // Wikipedia Rate Limiter
  if (!wikipediaRateLimiter.Allow(ctx))
    waitForWikipediaQuota()
  wikipediaHtml = getFromCacheOrWikipedia(title)
  
  // Claude Rate Limiter
  claudeRateLimiter = getClaudeRateLimiter()

  // Get words to translate using Frequency Calculator Pod
  commonWords = getWordsForPercentage(sourceLang, percent)

  // Parser Pod
  paragraphs = splitHtmlIntoParagraphs(wikipediaHtml)
  
  // RabbitMQ Message Broker
  publishParagraphsToQueue(paragraphs)

  // Multiple Processor Pods
  foreach (processor in processorPool) {
    while (hasWork) {
      paragraph = consumeFromQueue()
      
      if (!claudeRateLimiter.Allow(ctx)) {
        requeueWithBackoff(paragraph)
        continue
      }
      
      // Word Selection
      wordsToTranslate = findCommonWordsInText(paragraph, commonWords)
      
      // Claude API interaction
      codeSwitchedText = askClaudeToTranslate(
        paragraph,
        wordsToTranslate,
        targetLang
      )
      
      publishResult(codeSwitchedText)
    }
  }

  // Result Collector Pod
  return assembleAndValidateArticle()
}
```

## 📝 API Reference

### Code-Switch Request
```json
POST /codeswitch
{
    "title": "Article_Title",
    "sourceLang": "en",
    "targetLang": "sv",
    "percentage": 50.0
}
```

### Response
```json
{
    "html": "<processed content>",
    "title": "Article_Title",
    "language": "sv"
}
```

## 🔧 Configuration

The service can be configured through environment variables:

| Variable | Description | Default |
|----------|-------------|---------|
| `CLAUDE_API_KEY` | Anthropic API key | Required |
| `REDIS_URL` | Redis connection URL | `redis://redis-service:6379` |

## 📊 Example

Input text:
```
The cat was sleeping on the table
```

With 50% Swedish code-switching:
```
The cat var sovande på det table
```

## 🛠️ Development

### Building from Source
```bash
# Get dependencies
go mod tidy

# Build the services (as in the Dockerfile)
go build -o bin/gateway ./cmd/gateway/main.go
go build -o bin/processor ./cmd/processor/main.go
go build -o bin/frequency-calculator ./cmd/frequency-calculator/main.go
go build -o bin/result-collector ./cmd/result-collector/main.go
```

## 📈 Future Improvements

- [ ] Support for more language pairs
- [ ] Advanced grammar handling
- [ ] Real-time processing mode
- [ ] Performance optimization for long texts
- [ ] Web interface for easy testing

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 🤝 Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

1. Fork the repository
2. Create your feature branch
3. Commit your changes
4. Push to the branch
5. Open a Pull Request

## ✨ Acknowledgments

- [FrequencyWords](https://github.com/hermitdave/FrequencyWords) for language frequency data
- [Anthropic](https://www.anthropic.com/) for Claude AI capabilities