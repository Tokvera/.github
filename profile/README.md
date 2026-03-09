# Tokvera

**AI Cost Observability Platform**

Track, analyze, and optimize your AI infrastructure spending in real-time. From token-level precision to enterprise-scale insights.

## 🚀 What We Build

Tokvera provides complete visibility into your AI costs with:

- **Real-time Cost Tracking** - Monitor AI spending as it happens, down to individual requests
- **Error Heatmaps** - Visualize error patterns across time, endpoints, and models
- **Anomaly Detection** - Automatic detection of cost spikes and unusual patterns
- **Model Comparison** - Compare performance, cost, and error rates across AI models
- **Budget Management** - Set spending limits per project, model, or user
- **Multi-tenant Support** - Manage multiple workspaces and projects seamlessly

## 🔗 Integrations

Works seamlessly with your AI stack:

- **OpenAI** - GPT-4, GPT-3.5, and all OpenAI models
- **Anthropic Claude** - Track Claude requests with unified schema
- **Google Gemini** - Monitor Gemini usage with cost normalization
- **LangChain** - Monitor callback events in RAG and agent pipelines
- **LlamaIndex** - Track RAG pipeline performance
- **Vercel AI SDK** - Instrument streaming responses
- **FastAPI & Express** - Request-level trace context propagation
- **Background Jobs** - Maintain trace continuity across async workers

## 📊 Key Metrics

- **$2.4M** saved across teams
- **98%** cost visibility
- **3ms** average latency overhead

## 🌐 Links

- **Website**: [tokvera.org](https://tokvera.org)
- **Documentation**: [docs](https://tokvera.org/docs)
- **Dashboard**: [app.tokvera.org](https://app.tokvera.org)
- **Contact**: hello@tokvera.org

## 💡 Get Started

```bash
# Install SDK
npm install @tokvera/sdk
# or
pip install tokvera
```

```typescript
// Quick integration
import { Tokvera } from '@tokvera/sdk';

const tokvera = new Tokvera({
  apiKey: process.env.TOKVERA_API_KEY,
});

// Wrap your AI calls
const response = await tokvera.track({
  provider: 'openai',
  model: 'gpt-4',
  // ... your request
});
```

## 🤝 Contributing

We welcome contributions! Check out our repositories and feel free to open issues or pull requests.

## 📄 License

See individual repository licenses for details.

---

Built with ❤️ by the Tokvera team
