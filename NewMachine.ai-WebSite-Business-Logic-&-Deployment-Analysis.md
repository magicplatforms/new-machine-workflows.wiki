# Business Logic & Deployment Analysis

## Business Model Architecture

### Multi-Tenant SaaS Strategy

```mermaid
graph LR
    subgraph "Single Codebase"
        A[AI Consultant Toolkit Pro]
    end
    
    subgraph "Industry Verticals"
        B[Default Consulting]
        C[Healthcare AI]
        D[Developer Tools]
        E[Supply Chain]
        F[Legal Practice]
    end
    
    subgraph "Revenue Streams"
        G[Free Tier - Lead Gen]
        H[Starter Kit - $27-97]
        I[Professional - $227-497]
        J[Enterprise - $1275-4997]
        K[Premium Calls - $200]
    end
    
    A --> B & C & D & E & F
    B & C & D & E & F --> G & H & I & J & K
```

### Pricing Strategy by Vertical

```mermaid
graph TD
    subgraph "Pricing Ladder"
        A[Free Content] -->|Upsell| B[Starter Kit]
        B -->|Upgrade| C[Professional]
        C -->|Scale| D[Enterprise]
        
        A -.->|Cross-sell| E[Strategy Calls]
        B -.->|Cross-sell| E
        C -.->|Cross-sell| E
        D -.->|Cross-sell| E
    end
    
    subgraph "Price Points"
        A1[Free] --> B1[$27-$297]
        B1 --> C1[$227-$1497]
        C1 --> D1[$1275-$7497]
        E1[$200 per call]
    end
```

## Content Delivery Architecture

### Subdomain Routing Logic

```mermaid
flowchart TD
    A[User Visit] --> B{Check Domain}
    B -->|healthcare.site.com| C[Healthcare Config]
    B -->|developer.site.com| D[Developer Config]
    B -->|supply.site.com| E[Supply Chain Config]
    B -->|legal.site.com| F[Legal Config]
    B -->|www.site.com| G[Default Config]
    B -->|localhost:5173| H{Check URL Param}
    
    H -->|?subdomain=X| I[Load X Config]
    H -->|No param| G
    
    C & D & E & F & G & I --> J[Render UI]
```

### Content Configuration Structure

```mermaid
classDiagram
    class ContentConfig {
        +branding: Branding
        +hero: HeroSection
        +problemSection: ProblemSection
        +toolkitOverview: ToolkitOverview
        +pricing: PricingSection
        +theme: ThemeConfig
    }
    
    class Branding {
        +logo: string
        +companyName: string
        +tagline: string
    }
    
    class HeroSection {
        +badge: Badge
        +headline: Headlines
        +subheadline: string
        +valueProps: ValueProp[]
        +cta: CTAButtons
        +socialProof: string
    }
    
    class PricingSection {
        +title: string
        +subtitle: string
        +tiers: PricingTier[]
        +premiumOffer: PremiumOffer
    }
    
    ContentConfig --> Branding
    ContentConfig --> HeroSection
    ContentConfig --> PricingSection
```

## Deployment Scenarios

### 1. Local Development

```mermaid
sequenceDiagram
    participant Dev
    participant Vite
    participant Browser
    participant App

    Dev->>Vite: npm run dev
    Vite->>Vite: Start dev server :5173
    Dev->>Browser: Open localhost:5173
    Browser->>App: Load app
    App->>App: Enable subdomain switcher
    Dev->>Browser: ?subdomain=healthcare
    Browser->>App: Reload with healthcare config
```

### 2. Azure Static Web Apps Deployment

```mermaid
sequenceDiagram
    participant GitHub
    participant AzureDevOps
    participant AzureSWA
    participant CDN
    participant User

    GitHub->>AzureDevOps: Push to main
    AzureDevOps->>AzureDevOps: Run build pipeline
    AzureDevOps->>AzureDevOps: npm run build
    AzureDevOps->>AzureSWA: Deploy dist/
    AzureSWA->>CDN: Distribute globally
    
    User->>CDN: Visit *.azurestaticapps.net
    CDN->>User: Serve SPA
    Note over User: Subdomain switching enabled
```

### 3. Production Multi-Domain Setup

```mermaid
graph TB
    subgraph "DNS Configuration"
        A[healthcare.aiconsultant.com] --> D[Azure Static Web App]
        B[developer.aiconsultant.com] --> D
        C[supply.aiconsultant.com] --> D
        E[legal.aiconsultant.com] --> D
        F[www.aiconsultant.com] --> D
    end
    
    subgraph "Request Flow"
        D --> G{Parse Subdomain}
        G --> H[Load Config]
        H --> I[Render Content]
    end
```

## Business Intelligence & Analytics

### User Journey Tracking

```mermaid
stateDiagram-v2
    [*] --> Landing: Organic/Paid Traffic
    Landing --> FreeDownload: Download Free Content
    FreeDownload --> EmailCapture: Provide Email
    
    EmailCapture --> EmailNurture: Enter Email Sequence
    EmailNurture --> StarterPurchase: Buy Starter Kit
    
    StarterPurchase --> Usage: Use Product
    Usage --> Upgrade: Need More Features
    Upgrade --> Professional: Buy Pro Version
    
    Professional --> StrategyCall: Book Call
    Professional --> Enterprise: Scale Up
    
    Enterprise --> [*]: Retained Customer
```

### Conversion Funnel

```mermaid
graph TD
    A[100% - Page Visitors] --> B[40% - View Pricing]
    B --> C[15% - Click Free CTA]
    C --> D[10% - Complete Download]
    D --> E[5% - Purchase Starter]
    E --> F[2% - Upgrade to Pro]
    F --> G[0.5% - Enterprise]
    
    D --> H[3% - Book Strategy Call]
```

## Technical Optimizations

### Performance Considerations

```mermaid
graph LR
    subgraph "Build Optimizations"
        A[Vite Tree Shaking]
        B[Code Splitting]
        C[Lazy Loading]
        D[Asset Optimization]
    end
    
    subgraph "Runtime Optimizations"
        E[React.memo]
        F[useMemo Hooks]
        G[Lazy Components]
        H[CDN Caching]
    end
    
    subgraph "Content Delivery"
        I[Edge Caching]
        J[Gzip Compression]
        K[Image Optimization]
        L[Font Preloading]
    end
```

### SEO Strategy per Subdomain

```mermaid
graph TD
    subgraph "SEO Configuration"
        A[Dynamic Meta Tags]
        B[Subdomain-Specific Title]
        C[Industry Keywords]
        D[Structured Data]
    end
    
    subgraph "Content Strategy"
        E[Healthcare: Medical AI, HIPAA]
        F[Developer: AI Tools, MLOps]
        G[Supply: Logistics AI, Optimization]
        H[Legal: Legal Tech, Contract AI]
    end
    
    A --> E & F & G & H
    B --> E & F & G & H
    C --> E & F & G & H
    D --> E & F & G & H
```

## Security Considerations

### Content Security Policy

```mermaid
sequenceDiagram
    participant Browser
    participant App
    participant External
    
    Browser->>App: Load application
    App->>App: Apply CSP headers
    Note over App: script-src 'self'<br/>img-src 'self' data:<br/>style-src 'self' 'unsafe-inline'
    
    App->>Browser: Render UI
    Browser->>External: Block unauthorized scripts
    Browser->>App: Allow app resources
```

## Scaling Strategy

### Horizontal Scaling Approach

```mermaid
graph TB
    subgraph "Current Architecture"
        A[Single Codebase]
        B[5 Industry Configs]
        C[4 Pricing Tiers]
    end
    
    subgraph "Scaling Path"
        D[Add New Industries]
        E[Localization Support]
        F[White-Label Options]
        G[API Integration]
    end
    
    A --> D
    B --> E
    C --> F
    A & B & C --> G
```

## Key Business Insights

1. **Low Marginal Cost**: Adding new industry verticals only requires configuration changes, not code changes.

2. **Flexible Pricing**: Each vertical can have its own pricing strategy optimized for that market.

3. **Lead Generation**: Free tier acts as a lead magnet with email capture for nurturing.

4. **Upsell Path**: Clear progression from free → starter → professional → enterprise.

5. **Cross-Sell Opportunity**: Premium consulting calls available at all tiers.

6. **Market Positioning**: Former Big 3 consulting credentials add credibility.

7. **Scalable Architecture**: Can easily expand to new industries or geographies.

8. **Development Efficiency**: Subdomain demo allows easy testing of all configurations.

This architecture enables rapid market testing and expansion while maintaining a single, maintainable codebase.