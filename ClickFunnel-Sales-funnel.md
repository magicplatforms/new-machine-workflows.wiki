``` mermaid
sequenceDiagram
    participant V as Visitor
    participant W as Website
    participant E as Email System
    participant P as Payment System
    participant R as Retargeting
    participant M as Multi-Channel
    participant A as Analytics

    Note over V,W: PHASE 1: Foundation (Days 1-30)<br/>Budget: $500-$800/month

    %% Initial Visit & Lead Capture
    V->>W: Visits website (newmachine.ai)
    W->>V: Shows exit-intent popup (3-11% conversion)
    W->>V: Offers free lead magnet<br/>(AI workflow samples for 7-8 industries)
    V->>W: Provides email for free sample pack
    W->>E: Stores lead (ClickFunnels/Lovable+Supabase)
    
    %% Email Automation Begins
    E->>V: Immediate welcome email<br/>(3x more transactions than promos)
    Note right of E: Welcome emails are crucial<br/>High engagement moment
    
    E->>V: Day 1: Highlight tripwire offer<br/>($19.99 industry toolkit)
    
    alt Lead doesn't buy tripwire
        E->>V: Segment A: Nurture sequence<br/>- Success stories<br/>- Address objections<br/>- Limited time coupon
        V->>R: Added to retargeting audience
        R->>V: Facebook/Google ads reminder
    else Lead buys tripwire (5-15% conversion)
        V->>P: Purchases tripwire toolkit
        P->>W: Shows order bump checkbox<br/>(40% take rate, e.g., $5 bonus)
        P->>W: Immediate upsell offer<br/>($497-$997 master pack)
        
        alt Accepts upsell (15-30% conversion)
            V->>P: Purchases upsell
            E->>V: Segment C: VIP sequence<br/>- Onboarding<br/>- Premium add-ons<br/>- Referral requests
        else Declines upsell
            W->>V: Downsell offer<br/>(payment plan or lighter version)
            E->>V: Segment B: Education sequence<br/>- Build more value<br/>- Position upsell as next step
        end
    end

    Note over V,M: PHASE 2: Acceleration (Days 31-60)<br/>Budget: $1,500-$2,000/month

    %% Multi-Channel Expansion
    E->>M: Upgrade to ConvertKit Creator Plan
    M->>V: Push notifications setup (One Signal)<br/>(3,500% ROI vs 122% email)
    M->>V: SMS marketing (OmniSend)<br/>(45-90% open rates)
    
    %% Behavioral Triggers
    loop Behavioral Automation
        A->>E: Track user behavior
        E->>V: Triggered emails based on actions<br/>(6x more revenue than newsletters)
    end

    %% Cart Abandonment
    alt Cart abandoned
        E->>V: 3-email recovery sequence<br/>Hour 1: Reminder<br/>Day 1: Benefits<br/>Day 3: Discount<br/>(Recovers 10-15% of sales)
    end

    Note over V,M: PHASE 3: Scale (Days 61-90+)<br/>Budget: $3,000-$5,000+/month

    %% Advanced Strategies
    M->>V: Webinar funnel invitation
    V->>M: Attends webinar (70% teaching, 30% selling)
    M->>V: Limited time offer post-webinar<br/>(12-30% conversion from attendees)
    
    %% Community Building
    M->>V: Mighty Networks community access<br/>(3x course completion rates)
    V->>M: Engages with community
    M->>V: Weekly newsletters & tips<br/>(Long-term nurturing)
    
    %% Personalization
    Note over E,V: Industry-Specific Messaging<br/>HR: Compliance focus<br/>Finance: ROI focus<br/>Legal: Billable hours<br/>(26% engagement boost)

    %% Performance Metrics
    A->>A: Track KPIs<br/>- Welcome: 45%+ open, 15%+ click<br/>- Daily: <0.5% unsub, >10% open<br/>- Push: 60%+ opt-in<br/>- SMS: 45%+ open, <2% unsub<br/>- Community: 40%+ monthly active<br/>- Funnel: 5-10% lead to customer

    %% Platform Decision Box
    Note over W,P: Platform Choice:<br/>ClickFunnels: Fast, $97+/mo, limited custom<br/>Lovable.dev: Full control, AI-powered, more setup<br/>Both integrate with Stripe & email tools

    %% ROI Expectations
    Note over V,A: Expected ROI by Phase:<br/>Phase 1: 200-400% (90 days)<br/>Phase 2: 300-500% (6 months)<br/>Phase 3: 400-600% (ongoing)
```