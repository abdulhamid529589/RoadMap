https://www.youtube.com/watch?v=geQX1bL2oLI

# System Design Roadmap - Complete Guide

> A comprehensive guide to understanding different verticals of System Design and how to approach learning them.

📚 **Resource Link**: [hitesh.ai/system-design](https://hitesh.ai/system-design)

---

## Table of Contents

- [Introduction](#introduction)
- [What is System Design?](#what-is-system-design)
- [System Design Verticals](#system-design-verticals)
  - [1. Backend System Design](#1-backend-system-design)
  - [2. Frontend System Design](#2-frontend-system-design)
  - [3. Cloud Infrastructure System Design](#3-cloud-infrastructure-system-design)
  - [4. AI & Machine Learning System Design](#4-ai--machine-learning-system-design)
  - [5. Security & Privacy System Design](#5-security--privacy-system-design)
  - [6. Real-Time Streaming System Design](#6-real-time-streaming-system-design)
  - [7. Mobile & Edge System Design](#7-mobile--edge-system-design)
  - [8. Data Engineering & Analytics System Design](#8-data-engineering--analytics-system-design)
  - [9. SRE, Observability & Reliability System Design](#9-sre-observability--reliability-system-design)
- [The Full-Stack System Design Mindset](#the-full-stack-system-design-mindset)
- [Learning Path & Recommendations](#learning-path--recommendations)
- [Key Takeaways](#key-takeaways)

---

## Introduction

System Design is not a single monolithic subject - it's a vast multidisciplinary field with multiple specialized verticals. Different companies focus on different aspects based on their business needs:

- **PayTM**: Focus on payments, security, RBAC, authentication
- **Netflix/Hotstar**: Focus on caching, CDN, video streaming
- **Banking Sector**: Focus on fault tolerance, multi-cloud strategies, compliance

**Important**: No one masters all verticals. You develop a T-shaped expertise - broad overview of all areas with deep knowledge in one or two.

---

## What is System Design?

System design is about creating scalable, reliable, and maintainable systems. It involves understanding:

- How different components interact
- Where trade-offs occur
- How to make architectural decisions based on requirements
- How to handle scale, performance, and reliability

### Key Difference from Coding Interviews

- Coding interviews test algorithmic thinking
- System design interviews test architectural thinking and real-world problem-solving

---

## System Design Verticals

### 1. Backend System Design

**Most Common System Design Vertical**

#### Core Focus Areas

- **Handle Large Volume of Requests and Data**
  - Processing millions of requests
  - Managing massive datasets
  - Scaling strategies

- **Ensure Data Consistency and Durability**
  - Immediate consistency vs eventual consistency
  - Understanding trade-offs
  - Data integrity mechanisms

- **Maintain Performance While Scaling Horizontally**
  - Measuring performance metrics
  - Requests per second (RPS)
  - Response time optimization

- **Design for Reliability and Fault Tolerance**
  - Handling system failures
  - Multi-region deployments
  - Disaster recovery strategies

#### Example: ChaiNow - A Global Tea Delivery Service

**Key Challenges:**
- Handling millions of daily orders
- Choosing the right backend technology (Node.js, Spring, etc.)
- Determining server specifications (12GB RAM vs 16GB RAM)
- Routing requests efficiently through load balancers
- Implementing caching for frequently accessed data
- Supporting live order tracking via WebSockets and SSE
- Ensuring uptime even when data centers fail

#### What to Study

1. **Database Design**
   - ER Diagrams
   - SQL vs NoSQL trade-offs
   - Database selection criteria

2. **Data Replication & Sharding**
   - Replication strategies
   - Sharding patterns
   - Consistency models

3. **Caching**
   - Cache strategies
   - Redis, Memcached
   - Cache invalidation

4. **API & Networking**
   - REST vs GraphQL
   - TCP vs UDP
   - Server-client architecture

5. **Messaging Systems**
   - Message queues (SQS, RabbitMQ)
   - Event-driven architecture
   - Apache Kafka basics

6. **Scalability Patterns**
   - Load balancing strategies
   - Auto-scaling
   - Horizontal vs vertical scaling

7. **Observability**
   - Monitoring
   - Logging
   - Alerting

---

### 2. Frontend System Design

**One of the Most Underrated System Design Verticals**

#### Core Focus Areas

- **Deliver Performant and Maintainable User Interfaces**
  - Component architecture
  - Design systems
  - Code reusability

- **Build Super Modular Architecture Across Teams**
  - Micro-frontends
  - Component libraries
  - Cross-team collaboration

- **Improve Speed and User Experience Through Caching and Optimization**
  - Browser caching
  - Code splitting
  - Lazy loading

#### Famous Case Studies

1. **Gmail's Smart Loading**
   - Pre-loads data as soon as email is entered
   - Instant display after password entry
   - Excellent example of blending backend and frontend system design

2. **Instagram's Optimistic UI**
   - Immediate visual feedback on likes
   - Background database updates
   - Perceived performance optimization

3. **Loading Spinners**
   - Speed of animation affects user perception
   - Users judge app speed partially by loader design

#### Example: E-Commerce Shopping Cart Application

**Key Challenges:**
- Building reusable design systems (React component libraries)
- SSR vs SSG vs CSR decisions
- When to use Next.js vs Remix
- SEO performance optimization
- Data fetching strategies (React Query, SWR)
- Caching static assets
- Feature rollout with feature flags

#### What to Study

1. **Monolith vs Micro-Frontend Architecture**
   - Architecture patterns
   - When to use each approach
   - O'Reilly's Micro-Frontend book (recommended)

2. **Rendering Strategies**
   - CSR (Client-Side Rendering)
   - SSR (Server-Side Rendering)
   - SSG (Static Site Generation)
   - ISR (Incremental Static Regeneration)

3. **Browser Caching**
   - LocalStorage, SessionStorage
   - Service Workers
   - Cache strategies

4. **Image Rendering Strategies**
   - Lazy loading
   - Progressive loading
   - CDN optimization
   - Tools: ImageKit, Cloudinary

5. **Code Splitting & Lazy Loading**
   - Dynamic imports
   - Route-based splitting
   - Component-based splitting

6. **State Management**
   - State management at scale
   - Redux, Zustand, Jotai
   - Context API optimization

7. **Accessibility & Localization**
   - WCAG compliance
   - Internationalization (i18n)
   - Multi-language support

---

### 3. Cloud Infrastructure System Design

**Emerging Importance (7-10 years old domain)**

#### Core Focus Areas

- **Build Resilient and Scalable Cost-Effective Cloud Systems**
  - Cost optimization is key
  - Many companies struggle with cloud bills
  - Intelligent infrastructure design

- **Leverage Managed Services to Reduce Operational Overhead**
  - Managed services vs raw machines
  - When to use each
  - Cost-benefit analysis

- **Automate Provisioning, Scaling, and Monitoring**
  - Infrastructure as Code
  - Auto-scaling strategies
  - Monitoring automation

#### Real-World Example

A cloud training company ran their entire infrastructure on AWS Lambda so efficiently that they paid **zero AWS bills for 1-2 years**. Their lambdas were designed so intelligently that they stayed within free tier limits.

#### Example: ChaiCloud - A Multi-Region Platform

**Key Decisions:**
- EC2 vs Lambda - when to use each
- Storage: S3, RDS, or DynamoDB
- CloudFront for CDN
- Route 53 for DNS
- Monitoring with CloudWatch
- Infrastructure as Code with Terraform

#### What to Study

1. **Cloud Fundamentals (AWS/GCP/Azure)**
   - Core services
   - Service comparisons across providers
   - Pricing models

2. **Load Balancing & Auto-Scaling**
   - ELB, ALB, NLB
   - Auto-scaling groups
   - Health checks

3. **Multi-Regional High Availability**
   - Region vs Availability Zone
   - Cross-region replication
   - Disaster recovery

4. **VPC Design** (Highly recommended topic)
   - Custom VPC architecture
   - Subnets (public/private)
   - Route tables
   - Internet Gateway, NAT Gateway
   - Security Groups vs NACLs

5. **Monitoring & Alerting**
   - CloudWatch, Stackdriver
   - Custom metrics
   - Alert management

6. **Infrastructure as Code**
   - Terraform
   - CloudFormation
   - Pulumi

7. **CI/CD Pipelines**
   - Deployment strategies
   - Pipeline design
   - Automated testing

---

### 4. AI & Machine Learning System Design

**New and Growing Vertical**

#### Core Focus Areas

- **Process and Store Massive Data**
  - Data in terabytes or petabytes
  - Distributed storage
  - Data pipelines

- **Train Models in Distributed Environments**
  - Multi-machine training
  - Distributed computing
  - Resource management

- **Serve Models with Minimal Latency and High Accuracy**
  - Real-time inference
  - Model optimization
  - Response time requirements (not 15 minutes like some systems!)

#### Example: ChaiGPT - AI-Powered Chat System

**Key Components:**
- Collect and pre-process user and order data
- Build feature pipelines (Airflow, Kubeflow)
- Model training on GPUs/TPUs
- Serve predictions via FastAPI and TensorFlow Serving
- Continuous retraining with new data
- Performance monitoring

#### What to Study

1. **Data Ingestion, ETL, and Warehousing**
   - Extract, Transform, Load processes
   - Data pipeline design
   - Data warehouse architecture

2. **Model Versioning & Deployment**
   - MLOps practices
   - Model registry
   - A/B testing models

3. **Feature Stores**
   - Centralized feature management
   - Feature engineering
   - Feature serving

4. **Caching & Inference Optimization**
   - Model caching
   - Batch vs real-time inference
   - Hardware acceleration

5. **GPU vs TPU**
   - When to use GPUs
   - TPU advantages
   - Cloud providers for GPU/TPU (Digital Ocean, AWS, GCP)

6. **ML Frameworks**
   - TensorFlow Serving
   - FastAPI for ML
   - Model deployment patterns

**Note**: This is highly specialized. Even the author admits limited hands-on experience in all areas - this vertical can humble anyone!

---

### 5. Security & Privacy System Design

**Critical for Every Application**

#### Core Focus Areas

- **Protect Data at Rest and in Transit**
  - Encryption standards
  - Secure communication
  - Data protection mechanisms

- **Implement Robust Authentication and Authorization**
  - Understanding the difference
  - Implementation strategies
  - Security best practices

- **Prevent Abuse and Ensure Compliance with Global Laws**
  - GDPR, HIPAA compliance
  - Industry-specific regulations
  - Audit requirements

#### Compliance Examples

- **Hospitals**: HIPAA compliance
- **Banks**: PCI-DSS, financial regulations
- **Stock Trading (Zerodha)**: SEBI regulations
- **Educational Platforms (Stock Market Courses)**: Licensing requirements, digital signatures

#### Example: ChaiPay - Secure Payment Service

**Security Requirements:**
- OAuth and JWT implementation
- Role-Based Access Control (RBAC)
- Encryption: AES, RSA
- HTTPS enforcement
- Rate limiting
- Suspicious activity monitoring
- Audit logging

#### What to Study

1. **Authentication & Authorization Frameworks**
   - OAuth 2.0, OpenID Connect
   - JWT best practices
   - Session management

2. **Encryption Management**
   - Symmetric vs asymmetric encryption
   - Key management
   - Certificate management

3. **Secure API Design**
   - API security best practices
   - Input validation
   - SQL injection prevention

4. **Rate Limiting**
   - Rate limiting strategies
   - DDoS protection
   - Traffic throttling

5. **Compliance: GDPR, HIPAA**
   - Data privacy laws
   - Right to be forgotten
   - Data retention policies

6. **Audit Logs**
   - What to log
   - Log retention (how long?)
   - Where to store logs (S3, Glacier)

7. **Security Monitoring**
   - Intrusion detection
   - Security Information and Event Management (SIEM)
   - Threat intelligence

8. **Network Security**
   - Firewalls
   - VPN
   - Network segmentation

---

### 6. Real-Time Streaming System Design

**One of the Toughest Internet Problems**

#### Core Focus Areas

- **Deliver Updates Within Milliseconds**
  - Latency optimization
  - Real-time is actually "near-real-time"
  - Minimizing delays

- **Handle Concurrent Connections Efficiently**
  - Scalability challenges
  - Connection management
  - Resource optimization

- **Maintain Data Synchronization Across Clients**
  - Consistency challenges
  - Conflict resolution
  - State management

#### Author's Note

Even AWS doesn't have perfect solutions at scale. Cloudflare is doing impressive work in this space. Staying updated with new services is crucial.

#### Example: ChaiChat Live - Real-Time Discussion Platform

**Technical Requirements:**
- WebSockets for bidirectional communication
- Queue messaging (Kafka, Redis Streams)
- Handle reconnections gracefully
- Backpressure management
- Log monitoring

#### What to Study

1. **Event-Driven Architecture & Message Brokers** (MOST IMPORTANT)
   - Pub/Sub patterns
   - Message queuing
   - Event sourcing

2. **WebSockets** (Not the only solution!)
   - When to use WebSockets
   - Alternatives: SSE, polling
   - Scaling WebSockets

3. **Protocols: SSE, MQTT**
   - Server-Sent Events
   - MQTT for IoT
   - Protocol selection

4. **Stream Processing Frameworks**
   - Apache Kafka
   - Apache Flink
   - Apache Pulsar

5. **Consistency & State Synchronization**
   - Eventual consistency
   - CRDTs (Conflict-free Replicated Data Types)
   - Operational transformation

6. **Scaling Real-Time APIs**
   - Horizontal scaling strategies
   - Load balancing WebSockets
   - Session affinity

**Key Insight**: Real-time system design relies heavily on event-driven architecture and message brokers, NOT just WebSockets!

---

### 7. Mobile & Edge System Design

**Hidden Gem Vertical**

#### Why It Matters

- YouTube: Most consumed on mobile
- Duolingo: Primarily mobile-first
- Uber: Web exists, but mobile is primary
- Google has massive mobile teams

#### Core Focus Areas

- **Optimize Performance for Mobile Constraints**
  - No cookies in mobile
  - Limited resources
  - Battery considerations

- **Support Offline Usage**
  - Local data storage
  - Background synchronization
  - Conflict resolution

- **Efficient Background Sync**
  - When to sync
  - Battery-efficient processes
  - Data usage optimization

#### Examples

**Sudoku, Word Games, Scrabble**
- People play during commute without internet
- Games must work offline
- Scores sync when connection available

#### Example: ChaiGo App - Mobile Tea Ordering

**Technical Challenges:**
- Store orders locally (SQLite)
- Cross-platform: iOS, Android, Flutter
- Sync when network available
- Push notifications
- Edge function deployments

#### What to Study

1. **Offline Caching & Sync**
   - Local storage strategies
   - SQLite, Realm
   - IndexedDB for web

2. **Data Conflict Resolution**
   - Last-write-wins
   - CRDTs
   - Custom merge strategies

3. **CDN & Edge Functions**
   - Edge computing
   - CDN optimization
   - Global distribution

4. **Bandwidth Optimization**
   - Data compression
   - Progressive loading
   - Image optimization

5. **Battery-Efficient Background Processes**
   - iOS background tasks
   - Android WorkManager
   - Battery optimization strategies

6. **Push Notifications**
   - FCM (Firebase Cloud Messaging)
   - APNs (Apple Push Notification service)
   - Notification strategies

7. **Cross-Platform Development**
   - React Native
   - Flutter
   - Native vs hybrid trade-offs

**Million Dollar Industry**: Building observability tools for offline sync and mobile performance monitoring is a huge business opportunity!

---

### 8. Data Engineering & Analytics System Design

**Top-Tier System Design Complexity**

#### Who Needs This?

Companies building:
- Analytics dashboards
- Data pipelines
- Business intelligence tools
- Example: Zoho's ManageEngine Site24x7 - complete monitoring ecosystem

#### Core Focus Areas

- **Design Reliable ETL Pipelines**
  - Extract, Transform, Load
  - Data pipeline architecture
  - Error handling

- **Build Scalable Storage and Query Infrastructure**
  - Not regular SQL
  - Log-based queries
  - Distributed systems

- **Support Real-Time and Batch Analytics**
  - Stream processing
  - Batch processing
  - Lambda architecture

#### Example: ChaiAnalytics - Dashboard Tracking Global Tea Trends

**Or**: AWS Infrastructure Monitoring System
- Monitor infrastructure performance
- Identify optimization opportunities
- Detect unused services
- Cost optimization recommendations

#### What to Study

1. **OLTP vs OLAP Design**
   - Transaction processing
   - Analytical processing
   - Use case differences

2. **Data Warehousing & Data Lakes**
   - Star schema, snowflake schema
   - Data lake architecture
   - Lake house architecture

3. **ETL/ELT Architectures**
   - Pipeline design
   - Transformation strategies
   - Tool selection (dbt, Airflow)

4. **Dashboard & Reporting**
   - Visualization best practices
   - Query optimization
   - Caching strategies

5. **Tools**
   - Kafka (data ingestion)
   - dbt (data transformation)
   - Spark (processing)
   - BigQuery, Redshift (warehousing)
   - Superset (visualization)

**Note**: Highly ambitious projects requiring different scale levels. Not expected from SD1 or even SD2, but understanding basics is valuable.

---

### 9. SRE, Observability & Reliability System Design

**High-Impact, Often Overlooked Vertical**

#### Core Focus Areas

- **Detect and Diagnose Failures Quickly**
  - Before users tweet about it!
  - Proactive monitoring
  - Alert systems

- **Measure and Improve System Reliability**
  - SLOs, SLIs, SLAs
  - Uptime targets
  - Performance metrics

- **Enable Automatic Recovery**
  - Self-healing systems
  - Automated failover
  - Graceful degradation

#### Million Dollar Industry

Companies specializing in observability and uptime monitoring generate millions in revenue:
- Status page services
- Monitoring platforms
- Incident management

#### The PagerDuty Experience

**What is PagerDuty?**
- On-call management system
- Alerts engineers when services fail
- Rotational duty (1 week on, rotate to next person)
- Infamous alarm sound (nobody likes it!)
- Japanese vlog documented entire PagerDuty experience

**Search it**: Watch videos about PagerDuty experiences - very insightful!

#### Example: ChaiCloud Delivery Network - Observability Service

**Functions:**
- Monitor service uptime
- Collect metrics (Prometheus, OpenTelemetry)
- Visualize dashboards (Grafana)
- Alert on failures (PagerDuty)
- Automated recovery

#### Popular Services Showing Status

- Vercel status page
- GitHub status
- AWS status dashboard

All use heartbeat monitoring to track system health.

#### What to Study

1. **Metrics, Logs, Distributed Tracing**
   - The three pillars of observability
   - Metric collection
   - Log aggregation
   - Trace analysis

2. **SLOs, SLIs, SLAs**
   - Service Level Objectives
   - Service Level Indicators
   - Service Level Agreements
   - Setting realistic targets

3. **Incident Response & Escalations**
   - Incident management
   - Escalation policies
   - Communication protocols

4. **Chaos Engineering & Fault Injection**
   - Netflix's Chaos Monkey (famous research paper)
   - Testing failure scenarios
   - Building resilience

5. **Rollbacks, Canary Releases**
   - Deployment strategies
   - Blue-green deployments
   - Canary testing
   - Feature flags

6. **Release Candidates (RC)**
   - Beta releases
   - Early access programs
   - R1 releases
   - Testing phases

7. **Postmortems**
   - Blameless postmortems
   - Root cause analysis
   - Learning from failures

8. **Reliability Engineering**
   - Building fault-tolerant systems
   - Redundancy strategies
   - Graceful degradation

---

## The Full-Stack System Design Mindset

### What Does "Full-Stack" Mean in System Design?

Just like you don't know everything about:
- Databases when you start
- React when you start
- Backend when you start

...but you know **enough** to build a working application.

Similarly, **Full-Stack System Design** means:
- You don't need to master all verticals
- You need broad understanding across multiple areas
- You can touch on various topics (Grafana, observability, caching, etc.)
- You understand how layers interact
- You know where trade-offs occur

### T-Shaped Development

```
     ║ Deep expertise in one vertical
     ║
     ║
═════╩═════ Broad knowledge across all verticals
```

- **Horizontal bar**: Broad overview of all verticals
- **Vertical bar**: Deep expertise in 1-2 verticals

### Key Principle

> System Design lies in understanding how these layers interact and where trade-offs occur.

---

## Learning Path & Recommendations

### 1. Start with Fundamentals

Focus on topics that appear across multiple verticals:
- Databases (SQL vs NoSQL)
- Caching strategies
- Load balancing
- API design
- Networking basics

### 2. Choose Your Focus Based on Target Company

**PayTM, Stripe, Banking**
- Security & Privacy
- Payment systems
- Transactions per second (TPS)
- Compliance

**Netflix, Hotstar, YouTube**
- CDN & Caching
- Video streaming
- Real-time systems
- Content delivery

**AWS, Cloud Providers**
- Cloud infrastructure
- Multi-region architecture
- Cost optimization
- Managed services

**Data-Heavy Companies**
- Data engineering
- ETL pipelines
- Analytics
- Warehousing

### 3. Learn Through Case Studies

Common case studies across courses:
- **Gmail**: Smart pre-loading, instant display
- **Instagram**: Optimistic UI, like buttons
- **Amazon**: E-commerce architecture
- **Netflix Chaos Monkey**: Resilience testing
- **Uber**: Real-time tracking, geo-distribution

### 4. Build Projects

Don't just read - build:
- Simple chat application (WebSockets)
- URL shortener (caching, databases)
- Video streaming platform (CDN, encoding)
- Analytics dashboard (data pipelines)

### 5. Follow Industry Leaders

Stay updated with:
- Company engineering blogs (Netflix, Uber, Amazon)
- System design channels and resources
- Research papers
- Open source projects

### 6. Understand Trade-offs

Every decision has trade-offs:
- SQL vs NoSQL
- Monolith vs Microservices
- Managed services vs self-hosted
- Consistency vs Availability (CAP theorem)

### 7. Topics That Appear Everywhere

These are universal across verticals:
- **Load Balancing**: Distribute traffic
- **Caching**: Improve performance
- **Database Design**: Store data efficiently
- **API Design**: Interface communication
- **Monitoring**: Observability
- **Security**: Authentication, authorization
- **Scalability**: Handle growth

---

## Key Takeaways

### 1. System Design ≠ One Subject

It's a multidisciplinary skill encompassing the entire computer science field.

### 2. No One Masters Everything

Even senior engineers specialize in specific verticals based on their work experience.

### 3. Company Matters

Different companies focus on different verticals:
- Streaming companies → CDN, caching, video
- Fintech → Security, transactions, compliance
- Social media → Real-time, scale, feeds

### 4. It's About Context

Understanding:
- When to use what
- Why certain decisions are made
- What the trade-offs are

### 5. Continuous Learning

- System design evolves constantly
- New tools and services emerge
- Stay engaged with the ecosystem
- Learn from multiple sources

### 6. Practical Experience Matters

- Theory is important
- Hands-on experience is invaluable
- Building systems teaches you more than reading

### 7. Start Somewhere

Don't be overwhelmed by the breadth. Pick one vertical and go deep, then expand gradually.

---

## Additional Resources

### Recommended Books

1. **Designing Data-Intensive Applications** by Martin Kleppmann
2. **System Design Interview** by Alex Xu
3. **Micro-Frontend Architecture** by O'Reilly
4. **Site Reliability Engineering** by Google

### Online Platforms

- System design courses on various platforms
- Company engineering blogs
- GitHub repositories with system design examples
- YouTube channels (like "Chai aur Code")

### Practice Platforms

- Mock interviews
- LeetCode system design
- Interviewing.io
- Pramp

### Stay Connected

- Follow engineering blogs
- Join Discord/Slack communities
- Attend tech talks and conferences
- Contribute to open source

---

## Conclusion

System design is vast, and **this video can humble anyone** - no matter your experience level. There's always more to learn!

### Remember

- You don't need to know everything
- Focus on fundamentals first
- Specialize based on your career goals
- Keep learning and stay curious

### The Journey

1. **Beginner**: Learn broad concepts, build simple systems
2. **Intermediate**: Deep dive into specific verticals, understand trade-offs
3. **Advanced**: Design complex systems, mentor others, contribute to field

### Final Thoughts

> "System design is as vast as computer science itself. Every vertical complements the other. The stronger your fundamentals and the more you immerse yourself in the ecosystem, the better you become."

---

**Video Length**: ~45 minutes (one complete lecture session)

**Main Resource**: [hitesh.ai/system-design](https://hitesh.ai/system-design)

**Feedback**: Your engagement (views, shares, tweets) determines future content on this topic!

---

## Contributing

If you found this helpful:
- ⭐ Star this repository
- 🔄 Share with fellow developers
- 💬 Leave comments about what topics you'd like covered next
- 🐦 Tweet about it to spread the word

**Target**: 300 comments to continue this series!

---

*Created from "Chai aur Code" YouTube video transcript*
*Last Updated: 2024*