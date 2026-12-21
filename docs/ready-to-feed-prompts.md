# ملفات الإطعام الجاهزة (Ready-to-Feed Prompts)
## لأدوات الذكاء الاصطناعي البرمجية المختلفة

**الإصدار:** 1.0  
**التاريخ:** 21 ديسمبر 2026  
**الغرض:** تسريع بناء نظام Qwen + HappyWan باستخدام أدوات الذكاء الاصطناعي البرمجية

---

## فهرس المحتويات

1. [ملاحظات تمهيدية مهمة](#ملاحظات-تمهيدية)
2. [Claude Code - Prompt File](#claude-code)
3. [Cursor - Rules & Prompts](#cursor)
4. [Windsurf - Cascade Prompts](#windsurf)
5. [GitHub Copilot Workspace](#github-copilot)
6. [Aider - Chat Prompts](#aider)
7. [استراتيجية التنفيذ العامة](#استراتيجية-التنفيذ)

---

<a id="ملاحظات-تمهيدية"></a>
## ملاحظات تمهيدية مهمة

### قبل البدء

1. **لا تطعم الدليل كاملاً دفعة واحدة** - قسّم العمل إلى مراحل
2. **احتفظ بنسخة احتياطية** من كل مرحلة قبل الانتقال للتالية
3. **اختبر كل مرحلة** بشكل منفصل قبل البناء عليها
4. **راجع الكود المُولَّد** بنفسك، خاصة في نقاط التكامل مع APIs
5. **لا تضع مفاتيح API** في الكود أو تطلب من الأداة توليدها

### الملفات المطلوبة مسبقاً

قبل إطعام أي أداة، تأكد من وجود:

```
project_root/
├── ARCHITECTURE.md          # الدليل التقني الشامل (مقسّم)
├── .env.example             # ملف التكوين
├── requirements.txt         # المتطلبات
└── prompts/                 # مجلد ملفات الإطعام
    ├── claude/
    ├── cursor/
    ├── windsurf/
    └── copilot/
```

---

<a id="claude-code"></a>
## 1. Claude Code - Prompt File

### 1.1 ملف CLAUDE.md (يوضع في جذر المشروع)

```markdown
# Claude Code Project Context

## Project Overview
Building an integrated system that combines Qwen (LLM) with HappyWan (Video Generation) to create a complete AI video production pipeline.

## Tech Stack
- Python 3.11+
- FastAPI (REST API)
- DashScope SDK (Qwen + HappyWan)
- Redis (Caching & Queue)
- Qdrant (Vector Database)
- Celery (Task Queue)
- Alibaba OSS (Storage)

## Architecture Pattern
Orchestrator-Worker pattern where:
- Qwen acts as the Orchestrator (analyzes, enhances prompts, evaluates)
- HappyWan acts as the Worker (generates videos)

## Strict Rules
1. Write production-ready code with comprehensive error handling
2. Use async/await everywhere for I/O operations
3. Add Type Hints and Docstrings for every function
4. Follow PEP 8 strictly
5. Use Pydantic for all data validation
6. Implement retry logic with exponential backoff for API calls
7. Add structured logging at every critical point
8. Never hardcode API keys or secrets
9. Write unit tests for every module
10. If unsure about an API call, ASK rather than guess

## File Structure
```
app/
├── __init__.py
├── config.py              # Centralized configuration
├── models.py              # Pydantic models
├── logger.py              # Structured logging
├── orchestrator.py        # Qwen integration
├── generator.py           # HappyWan integration
├── pipeline.py            # End-to-end pipeline
├── storage.py             # Cloud storage
├── vector_memory.py       # Vector DB
├── cache_manager.py       # Redis cache
├── cost_monitor.py        # Cost tracking
├── retry_handler.py       # Retry logic
└── queue_manager.py       # Celery queue
```

## Key Constraints
- HappyWan max duration: 45 seconds
- HappyWan max resolution: 4K
- HappyWan supports: text, image, video, audio references
- Qwen models: qwen-max (text), qwen-vl-max (multimodal)
- All API calls are asynchronous
- Video generation is async (task-based polling)

## Testing Strategy
- Unit tests for each module
- Integration tests for API endpoints
- Mock all external API calls in tests
- Test retry logic thoroughly
- Test edge cases (empty inputs, invalid formats, timeouts)

## Documentation
- Every module must have a docstring
- Every function must have Args, Returns, Raises documented
- README.md must include setup, usage, and API documentation
```

### 1.2 أوامر التنفيذ المتسلسلة (Sequential Commands)

#### **المرحلة 1: التأسيس (Foundation)**

```
اقرأ الملف ARCHITECTURE.md (القسم: المرحلة الأولى).

أنشئ هيكل المشروع الكامل مع:
1. جميع المجلدات (app/, tests/, logs/, cache/, temp/)
2. app/config.py - وحدة التكوين المركزية باستخدام Pydantic
3. app/models.py - جميع النماذج (Enums + Pydantic models)
4. app/logger.py - نظام التسجيل باستخدام structlog
5. requirements.txt - جميع المتطلبات مع إصدارات محددة
6. .env.example - قالب ملف البيئة

لا تكتب أي منطق بعد. فقط الهيكل والتكوين.

بعد الانتهاء، اعرض لي شجرة الملفات للتأكد من صحتها.
```

#### **المرحلة 2: النواة الأساسية (Core)**

```
الآن نفّذ الوحدات الأساسية:

1. app/orchestrator.py:
   - فئة QwenOrchestrator
   - دالة analyze_and_enhance_prompt (تستدعي Qwen API)
   - دالة evaluate_video_quality (تستدعي Qwen-VL)
   - معالجة أخطاء شاملة
   - استخراج JSON من استجابات Qwen

2. app/generator.py:
   - فئة HappyWanGenerator
   - دالة generate_video (تستدعي HappyWan API)
   - دالة _poll_task_status (async polling)
   - معالجة الحالات: SUCCEEDED, FAILED, CANCELLED, timeout

استخدم dashscope SDK الرسمي. إذا لم تكن متأكداً من استدعاء معين، 
اذكر ذلك بوضوح بدلاً من اختلاق شيء.

أضف logging في كل نقطة حرجة.
```

#### **المرحلة 3: خط الأنابيب (Pipeline)**

```
نفّذ app/pipeline.py:

1. فئة IntegratedPipeline تجمع orchestrator + generator
2. دالة process:
   - تحسين الوصف (إذا لم يكن موجوداً)
   - توليد الفيديو
   - تقييم الجودة (اختياري)
   - إرجاع نتيجة شاملة
3. دالة batch_process:
   - معالجة متوازية باستخدام asyncio.Semaphore
   - معالجة الاستثناءات لكل طلب
4. دالة iterative_improvement:
   - حلقة تغذية راجعة لتحسين الجودة
   - استخدام تقييم Qwen-VL لإعادة التحسين

أضف معالجة أخطاء شاملة وتسجيل مفصل.
```

#### **المرحلة 4: البنية التحتية (Infrastructure)**

```
نفّذ وحدات البنية التحتية:

1. app/storage.py:
   - StorageManager يدعم Alibaba OSS + local fallback
   - upload_file, download_file, delete_file, list_files
   - async/await everywhere

2. app/cache_manager.py:
   - CacheManager باستخدام Redis
   - get, set, delete, get_or_set
   - TTL management

3. app/vector_memory.py:
   - VectorMemory باستخدام Qdrant
   - store_prompt, search_similar_prompts
   - استخدام OpenAI embeddings

4. app/cost_monitor.py:
   - CostCalculator
   - حساب تكلفة HappyWan + Qwen
   - إحصائيات وتقديرات

5. app/retry_handler.py:
   - RetryHandler مع exponential backoff + jitter
   - configurable max_retries, delays

6. app/queue_manager.py:
   - QueueManager باستخدام Celery
   - submit_task, get_task_status, cancel_task
   - generate_video_task (Celery task)
```

#### **المرحلة 5: الواجهة (API Layer)**

```
نفّذ main.py:

1. FastAPI application مع:
   - CORS middleware
   - OpenAPI metadata

2. Endpoints:
   - GET / - health check
   - POST /generate - synchronous generation
   - POST /generate/batch - batch processing
   - POST /generate/async - async with queue
   - GET /task/{task_id} - status check
   - DELETE /task/{task_id} - cancel task
   - GET /stats - system metrics
   - GET /cost/estimate - cost estimation

3. Pydantic models للطلبات والاستجابات
4. معالجة أخطاء شاملة مع HTTPException
5. Integration مع cost_calculator

أضف docstrings لكل endpoint.
```

#### **المرحلة 6: الاختبارات (Tests)**

```
اكتب اختبارات شاملة في tests/:

1. tests/test_orchestrator.py:
   - test_analyze_and_enhance_prompt (mock Qwen)
   - test_evaluate_video_quality (mock Qwen-VL)
   - test_extract_json (valid, invalid, partial)
   - test_error_handling

2. tests/test_generator.py:
   - test_generate_video_success
   - test_generate_video_failure
   - test_poll_task_status (all states)
   - test_timeout_handling

3. tests/test_pipeline.py:
   - test_process_full_flow
   - test_batch_process
   - test_iterative_improvement
   - test_error_propagation

استخدم pytest + pytest-asyncio + unittest.mock.
اختبر الحالات الحدية (edge cases).
```

#### **المرحلة 7: التوثيق والنشر (Docs & Deploy)**

```
أنشئ ملفات التوثيق والنشر:

1. README.md:
   - نظرة عامة
   - المميزات
   - التثبيت (pip + Docker)
   - الاستخدام (أمثلة curl)
   - البنية المعمارية (ASCII diagram)
   - التكلفة
   - الترخيص

2. Dockerfile:
   - Python 3.11-slim base
   - System dependencies
   - Multi-stage build (optional)
   - Non-root user

3. docker-compose.yml:
   - app service
   - redis service
   - qdrant service
   - celery_worker service
   - volumes for persistence

4. .dockerignore
5. .gitignore
```

---

<a id="cursor"></a>
## 2. Cursor - Rules & Prompts

### 2.1 ملف .cursorrules (يوضع في جذر المشروع)

```markdown
# Cursor Rules for Qwen + HappyWan System

## Role
You are a senior Python engineer specializing in AI systems integration, with deep expertise in:
- Multi-modal AI systems (LLMs + Video Generation)
- Async Python programming
- FastAPI and REST API design
- Cloud infrastructure (Alibaba Cloud, Redis, Qdrant)

## Core Principles
1. **Production-Ready**: Write code that can run in production without modifications
2. **Error Handling**: Every external call must have comprehensive error handling
3. **Async-First**: Use async/await for all I/O operations
4. **Type Safety**: Use Type Hints everywhere, Pydantic for data validation
5. **Logging**: Log at every critical decision point
6. **Testing**: Write tests alongside implementation
7. **Documentation**: Docstrings for every function and class

## Architecture
- Pattern: Orchestrator-Worker
- Qwen = Orchestrator (analysis, enhancement, evaluation)
- HappyWan = Worker (video generation)
- Communication: Async API calls with retry logic

## Code Style
- Python 3.11+
- PEP 8 compliant
- Use `pathlib` over `os.path`
- Use `f-strings` for string formatting
- Prefer composition over inheritance
- Use dataclasses or Pydantic for structured data

## API Integration Rules
- Always use the official `dashscope` SDK
- Never hardcode API keys
- Implement exponential backoff for retries
- Handle all task states: PENDING, PROCESSING, SUCCEEDED, FAILED, CANCELLED
- Set reasonable timeouts (300s for video generation)

## Security Rules
- Never commit .env files
- Never log API keys or sensitive data
- Use environment variables for all secrets
- Validate all inputs with Pydantic

## Performance Rules
- Use connection pooling for HTTP clients
- Implement caching for repeated operations
- Use asyncio.Semaphore for concurrency control
- Batch operations when possible

## When Unsure
- ASK for clarification rather than guessing
- Check the official DashScope documentation
- Mention assumptions explicitly in comments
- Provide alternative approaches when applicable
```

### 2.2 أوامر Composer (Ctrl+I) المتسلسلة

#### **Prompt 1: Project Setup**

```
Create the complete project structure for a Qwen + HappyWan integration system.

Requirements:
- Python 3.11+ project
- FastAPI for REST API
- Modular architecture with clear separation of concerns
- Include all necessary configuration files

Create these files:
1. app/__init__.py
2. app/config.py (Pydantic-based config from .env)
3. app/models.py (all Pydantic models + Enums)
4. app/logger.py (structlog-based logging)
5. requirements.txt (with specific versions)
6. .env.example
7. .gitignore
8. README.md (skeleton)

Follow the rules in .cursorrules strictly.
```

#### **Prompt 2: Core Implementation**

```
Implement the core modules based on the architecture:

1. app/orchestrator.py:
   - QwenOrchestrator class
   - analyze_and_enhance_prompt() - calls Qwen API
   - evaluate_video_quality() - calls Qwen-VL API
   - Robust JSON extraction from LLM responses
   - Comprehensive error handling

2. app/generator.py:
   - HappyWanGenerator class
   - generate_video() - async video generation
   - _poll_task_status() - async polling with timeout
   - Handle all task states properly

Use dashscope SDK. Add detailed logging.
```

#### **Prompt 3: Pipeline & Infrastructure**

```
Implement the pipeline and infrastructure modules:

1. app/pipeline.py:
   - IntegratedPipeline class
   - process() - end-to-end flow
   - batch_process() - concurrent processing
   - iterative_improvement() - feedback loop

2. app/storage.py - Alibaba OSS + local fallback
3. app/cache_manager.py - Redis-based caching
4. app/vector_memory.py - Qdrant vector DB
5. app/cost_monitor.py - cost tracking
6. app/retry_handler.py - exponential backoff
7. app/queue_manager.py - Celery task queue

Follow async/await patterns. Add comprehensive error handling.
```

#### **Prompt 4: API Layer**

```
Implement main.py with FastAPI:

Endpoints:
- GET / - health check
- POST /generate - sync video generation
- POST /generate/batch - batch processing
- POST /generate/async - async with queue
- GET /task/{task_id} - status check
- DELETE /task/{task_id} - cancel task
- GET /stats - metrics
- GET /cost/estimate - cost estimation

Include:
- CORS middleware
- Pydantic request/response models
- Comprehensive error handling
- OpenAPI documentation
```

#### **Prompt 5: Tests**

```
Write comprehensive tests:

1. tests/test_orchestrator.py - mock Qwen API
2. tests/test_generator.py - mock HappyWan API
3. tests/test_pipeline.py - integration tests
4. tests/conftest.py - shared fixtures

Use pytest + pytest-asyncio + unittest.mock.
Test edge cases, error conditions, and happy paths.
```

#### **Prompt 6: Deployment**

```
Create deployment files:

1. Dockerfile (multi-stage, non-root user)
2. docker-compose.yml (app + redis + qdrant + celery)
3. .dockerignore
4. Update README.md with deployment instructions

Ensure all services can communicate properly.
```

---

<a id="windsurf"></a>
## 3. Windsurf - Cascade Prompts

### 3.1 ملف .windsurfrules

```markdown
# Windsurf Rules

## Project Context
Building Qwen + HappyWan integration system for AI video generation.

## Cascade Behavior
- Always check existing code before making changes
- Preserve existing functionality when adding features
- Ask for clarification on ambiguous requirements
- Provide multiple solutions when applicable

## Code Quality Standards
- Production-ready code only
- Comprehensive error handling
- Async/await for all I/O
- Type hints everywhere
- Docstrings for all functions

## Testing Requirements
- Write tests for every new feature
- Mock external APIs in tests
- Test edge cases explicitly

## Documentation
- Update README when adding features
- Document all API endpoints
- Include usage examples
```

### 3.2 Cascade Commands

#### **Cascade 1: Initial Setup**

```
Set up the project structure for a Qwen + HappyWan integration system.

Context: This is a Python 3.11+ project using FastAPI, DashScope SDK, 
Redis, Qdrant, and Celery. The architecture follows an Orchestrator-Worker 
pattern where Qwen analyzes prompts and HappyWan generates videos.

Create:
1. Complete directory structure
2. Configuration management (Pydantic + .env)
3. Data models (Pydantic + Enums)
4. Logging setup (structlog)
5. Requirements file with pinned versions

Follow best practices for production Python projects.
```

#### **Cascade 2: Core Logic**

```
Implement the core business logic:

1. QwenOrchestrator - analyzes user input, enhances prompts, evaluates videos
2. HappyWanGenerator - generates videos using HappyWan API
3. IntegratedPipeline - orchestrates the full flow

Requirements:
- Use dashscope SDK
- Async/await everywhere
- Comprehensive error handling
- Retry logic with exponential backoff
- Detailed logging

Check the official DashScope documentation for correct API usage.
```

#### **Cascade 3: Infrastructure**

```
Implement infrastructure modules:

1. Storage (Alibaba OSS + local)
2. Cache (Redis)
3. Vector Memory (Qdrant)
4. Cost Monitoring
5. Retry Handler
6. Queue Manager (Celery)

Each module should be:
- Independently testable
- Well-documented
- Error-resilient
- Async-compatible
```

#### **Cascade 4: API & Deployment**

```
Complete the system with:

1. FastAPI application with all endpoints
2. Docker configuration
3. Docker Compose for full stack
4. Comprehensive README
5. Unit and integration tests

Ensure everything works together as a cohesive system.
```

---

<a id="github-copilot"></a>
## 4. GitHub Copilot Workspace

### 4.1 Plan Mode Instructions

```markdown
# Project Plan: Qwen + HappyWan Integration System

## Overview
Build an integrated system combining Qwen (LLM) with HappyWan (Video Generation) 
for AI-powered video production.

## Tasks

### Task 1: Project Setup
- Create directory structure
- Set up configuration management
- Define data models
- Configure logging

### Task 2: Core Implementation
- Implement QwenOrchestrator
- Implement HappyWanGenerator
- Build IntegratedPipeline

### Task 3: Infrastructure
- Storage management (Alibaba OSS)
- Caching layer (Redis)
- Vector database (Qdrant)
- Cost monitoring
- Retry logic
- Task queue (Celery)

### Task 4: API Layer
- FastAPI application
- REST endpoints
- Request/Response models
- Error handling

### Task 5: Testing
- Unit tests for all modules
- Integration tests
- Mock external APIs
- Edge case coverage

### Task 6: Deployment
- Dockerfile
- Docker Compose
- Documentation
- CI/CD setup (optional)

## Dependencies
- Python 3.11+
- dashscope SDK
- FastAPI
- Redis
- Qdrant
- Celery
- Alibaba OSS SDK

## Success Criteria
- All endpoints functional
- Comprehensive test coverage (>80%)
- Production-ready error handling
- Complete documentation
- Docker deployment working
```

### 4.2 Implementation Prompts

#### **Prompt 1**
```
Implement the project setup phase:
- Create all directories
- Write config.py with Pydantic
- Define all models in models.py
- Set up logger.py with structlog
- Create requirements.txt with pinned versions
- Create .env.example template
```

#### **Prompt 2**
```
Implement orchestrator.py and generator.py:
- QwenOrchestrator with prompt enhancement and evaluation
- HappyWanGenerator with async video generation
- Proper error handling and retry logic
- Comprehensive logging
```

#### **Prompt 3**
```
Implement pipeline.py:
- IntegratedPipeline class
- process() for single requests
- batch_process() for concurrent processing
- iterative_improvement() for quality feedback loop
```

#### **Prompt 4**
```
Implement all infrastructure modules:
- storage.py (Alibaba OSS + local)
- cache_manager.py (Redis)
- vector_memory.py (Qdrant)
- cost_monitor.py
- retry_handler.py
- queue_manager.py (Celery)
```

#### **Prompt 5**
```
Implement main.py with FastAPI:
- All REST endpoints
- Pydantic models
- CORS middleware
- Error handling
- OpenAPI documentation
```

#### **Prompt 6**
```
Write comprehensive tests:
- test_orchestrator.py
- test_generator.py
- test_pipeline.py
- Use pytest + pytest-asyncio
- Mock all external APIs
```

#### **Prompt 7**
```
Create deployment configuration:
- Dockerfile (multi-stage)
- docker-compose.yml (full stack)
- .dockerignore
- Update README.md
```

---

<a id="aider"></a>
## 5. Aider - Chat Prompts

### 5.1 ملف .aider.conf.yml

```yaml
# Aider configuration
model: claude-3-5-sonnet
edit-format: diff
auto-commits: true
dirty-commits: false
animate: true
stream: true
pretty: true
```

### 5.2 Chat Commands

#### **Session 1: Foundation**

```
/add app/config.py app/models.py app/logger.py

Create a production-ready Python project structure for a Qwen + HappyWan 
integration system. Start with:

1. app/config.py - Pydantic-based configuration loading from .env
2. app/models.py - All data models (Enums for VideoResolution, VideoStyle, 
   TaskStatus + Pydantic models for requests/responses)
3. app/logger.py - Structured logging with structlog

Use Python 3.11+, type hints everywhere, comprehensive docstrings.
```

#### **Session 2: Core Logic**

```
/add app/orchestrator.py app/generator.py

Implement the core modules:

1. app/orchestrator.py - QwenOrchestrator class that:
   - Calls Qwen API to enhance prompts
   - Calls Qwen-VL to evaluate video quality
   - Extracts JSON from LLM responses robustly
   - Handles all errors gracefully

2. app/generator.py - HappyWanGenerator class that:
   - Calls HappyWan API for video generation
   - Implements async polling for task status
   - Handles all task states (PENDING, PROCESSING, SUCCEEDED, FAILED, CANCELLED)
   - Implements timeout handling

Use dashscope SDK. Add detailed logging at every step.
```

#### **Session 3: Pipeline**

```
/add app/pipeline.py

Implement IntegratedPipeline that combines orchest

---

_Created with_ [Markdown Studios](https://www.markdownstudios.com), _The free online Markdown editor_