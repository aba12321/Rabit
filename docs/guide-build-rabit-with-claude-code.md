# دليل بناء تطبيق Rabit باستخدام Claude Code
## الربط المتكامل بين Qwen و HappyWan

**الإصدار:** 1.0  
**التاريخ:** 21 ديسمبر 2026  
**الهدف:** دليل عملي تفصيلي لبناء تطبيق "Rabit" باستخدام Claude Code

---

## فهرس المحتويات

1. [مقدمة عن مشروع Rabit](#مقدمة)
2. [المتطلبات المسبقة](#المتطلبات)
3. [تثبيت Claude Code وإعداده](#تثبيت-claude)
4. [إعداد بيئة العمل](#إعداد-البيئة)
5. [استراتيجية الإطعام الأمثل](#استراتيجية-الإطعام)
6. [المرحلة 1: التأسيس](#المرحلة-1)
7. [المرحلة 2: النواة الأساسية](#المرحلة-2)
8. [المرحلة 3: خط الأنابيب](#المرحلة-3)
9. [المرحلة 4: البنية التحتية](#المرحلة-4)
10. [المرحلة 5: الواجهة البرمجية](#المرحلة-5)
11. [المرحلة 6: الاختبارات](#المرحلة-6)
12. [المرحلة 7: التوثيق والنشر](#المرحلة-7)
13. [نصائح للتحقق والجودة](#التحقق)
14. [حل المشكلات الشائعة](#حل-المشكلات)
15. [الخاتمة](#الخاتمة)

---

<a id="مقدمة"></a>
## 1. مقدمة عن مشروع Rabit

### 1.1 ما هو تطبيق Rabit؟

**Rabit** (اختصار لـ **R**apid **A**I **B**ridge for **I**ntegrated **T**asks) هو تطبيق برمجي متكامل يهدف إلى:

- **الربط الذكي** بين نموذج Qwen (للنصوص والتحليل) ونموذج HappyWan (لتوليد الفيديو)
- **تحويل الأوصاف النصية** البسيطة إلى فيديوهات احترافية عالية الجودة
- **أتمتة سير العمل** من النص إلى الفيديو دون تدخل يدوي
- **توفير واجهة برمجية** (API) قابلة للاستخدام في تطبيقات أخرى

### 1.2 لماذا Claude Code؟

Claude Code هو الأداة الأنسب لبناء Rabit للأسباب التالية:

| الميزة | الفائدة في مشروع Rabit |
|--------|------------------------|
| **نافذة سياق كبيرة** (200K tokens) | يمكن إطعام الدليل الشامل كاملاً |
| **فهم معماري عميق** | يفهم أنماط Orchestrator-Worker |
| **دعم Python المتقدم** | يتقن async/await و FastAPI |
| **القدرة على التعديل** | يعدل الكود بناءً على ملاحظاتك |
| **التكامل مع الملفات** | يقرأ ويكتب الملفات مباشرة |

### 1.3 العلاقة بين الملفين السابقين

```
┌─────────────────────────────────────────────────────────┐
│         الملف الأول: الدليل التقني الشامل                │
│    (Qwen_HappyWan_Complete_Guide.md)                     │
│                                                         │
│  • البنية المعمارية الكاملة                             │
│  • جميع الأكواد التفصيلية                               │
│  • المقارنة بين النماذج                                 │
│  • ملفات Docker والنشر                                  │
└────────────────────────┬────────────────────────────────┘
                         │
                         │ يُستخدم كمرجع تقني
                         │
┌────────────────────────▼────────────────────────────────┐
│         الملف الثاني: ملفات الإطعام الجاهزة              │
│    (Ready_to_Feed_Prompts.md)                            │
│                                                         │
│  • أوامر Claude Code المحددة                            │
│  • استراتيجية التقسيم                                    │
│  • نقاط التحقق                                          │
│  • حل المشكلات                                          │
└─────────────────────────────────────────────────────────┘
```

---

<a id="المتطلبات"></a>
## 2. المتطلبات المسبقة

### 2.1 المتطلبات التقنية

قبل البدء، تأكد من توفر:

```bash
# نظام التشغيل
- Windows 10/11 أو macOS 12+ أو Linux (Ubuntu 20.04+)

# Python
- Python 3.11 أو أحدث
- تحقق: python --version

# Git
- Git 2.30 أو أحدث
- تحقق: git --version

# Node.js (لـ Claude Code)
- Node.js 18 أو أحدث
- تحقق: node --version

# مساحة تخزين
- 2 GB على الأقل
```

### 2.2 الحسابات والوصول

```
✅ حساب GitHub (لـ Claude Code)
✅ حساب Alibaba Cloud مع:
   - DashScope API Key فعّال
   - صلاحية الوصول إلى Qwen و HappyWan
✅ حساب OpenAI (اختياري، للـ embeddings)
✅ بطاقة ائتمان مفعّلة (للدفع عبر API)
```

### 2.3 الحصول على مفاتيح API

#### **DashScope API Key:**

1. ادخل على [https://dashscope.console.aliyun.com/](https://dashscope.console.aliyun.com/)
2. سجّل الدخول بحساب Alibaba Cloud
3. اذهب إلى `API Key Management`
4. اضغط `Create API Key`
5. انسخ المفتاح (يبدأ بـ `sk-`)
6. **احفظه في مكان آمن** (لن يظهر مرة أخرى)

#### **OpenAI API Key (اختياري):**

1. ادخل على [https://platform.openai.com/api-keys](https://platform.openai.com/api-keys)
2. اضغط `Create new secret key`
3. انسخ المفتاح واحفظه

---

<a id="تثبيت-claude"></a>
## 3. تثبيت Claude Code وإعداده

### 3.1 تثبيت Claude Code

#### **على Windows:**

```powershell
# افتح PowerShell كمسؤول (Admin)
# ثبّت Claude Code عبر npm
npm install -g @anthropic-ai/claude-code

# تحقق من التثبيت
claude --version
```

#### **على macOS/Linux:**

```bash
# افتح Terminal
# ثبّت Claude Code
npm install -g @anthropic-ai/claude-code

# تحقق من التثبيت
claude --version
```

### 3.2 المصادقة الأولية

```bash
# شغّل الأمر التالي
claude

# سيطلب منك تسجيل الدخول
# افتح الرابط المعروض في المتصفح
# سجّل الدخول بحساب Anthropic
# ارجع إلى Terminal واضغط Enter
```

### 3.3 إعداد Claude Code للمشروع

أنشئ ملف إعدادات خاص بالمشروع:

```bash
# في مجلد المشروع (سننشئه لاحقاً)
mkdir -p .claude
touch .claude/settings.json
```

محتوى `settings.json`:

```json
{
  "permissions": {
    "allow": [
      "Read",
      "Write",
      "Edit",
      "Execute",
      "Search"
    ],
    "deny": [
      "Delete"
    ]
  },
  "model": "claude-3-5-sonnet",
  "maxTokens": 8192,
  "temperature": 0.3
}
```

---

<a id="إعداد-البيئة"></a>
## 4. إعداد بيئة العمل

### 4.1 إنشاء هيكل المشروع

```bash
# أنشئ مجلد المشروع
mkdir rabit-project
cd rabit-project

# هيّئ مستودع Git
git init

# أنشئ هيكل المجلدات
mkdir -p app tests logs cache temp prompts docs

# أنشئ الملفات الأساسية
touch .env .env.example .gitignore README.md
touch ARCHITECTURE.md PROMPTS.md
```

### 4.2 إعداد ملف .gitignore

```bash
# افتح .gitignore وأضف:
cat > .gitignore << 'EOF'
# Python
__pycache__/
*.py[cod]
*$py.class
*.so
.Python
env/
venv/
ENV/
build/
develop-eggs/
dist/
downloads/
eggs/
.eggs/
lib/
lib64/
parts/
sdist/
var/
wheels/
*.egg-info/
.installed.cfg
*.egg

# Environment
.env
.env.local
.env.*.local

# IDE
.vscode/
.idea/
*.swp
*.swo
*~

# Logs
logs/
*.log

# Cache
cache/
temp/
.qdrant/

# OS
.DS_Store
Thumbs.db

# Testing
.pytest_cache/
.coverage
htmlcov/
.tox/

# Docker
*.pid
*.seed
*.pid.lock
EOF
```

### 4.3 إعداد ملف .env.example

```bash
cat > .env.example << 'EOF'
# ============================================
# Rabit - Environment Configuration
# ============================================

# API Keys (احصل عليها من المزودين)
DASHSCOPE_API_KEY=sk-your-dashscope-key-here
OPENAI_API_KEY=sk-your-openai-key-here

# Model Configuration
QWEN_MODEL=qwen-max
QWEN_VL_MODEL=qwen-vl-max
HAPPYWAN_MODEL=happywan-prime
HAPPYWAN_STANDARD_MODEL=happywan-standard

# Storage Configuration
STORAGE_PROVIDER=local
OSS_BUCKET=your-bucket-name
OSS_ENDPOINT=oss-cn-hangzhou.aliyuncs.com
OSS_ACCESS_KEY=your-access-key
OSS_ACCESS_SECRET=your-access-secret

# Redis Configuration
REDIS_URL=redis://localhost:6379/0
REDIS_PASSWORD=

# Celery Configuration
CELERY_BROKER_URL=redis://localhost:6379/1
CELERY_RESULT_BACKEND=redis://localhost:6379/2

# Performance
LOG_LEVEL=INFO
MAX_CONCURRENT_TASKS=10
REQUEST_TIMEOUT=300

# Application
APP_NAME=Rabit
APP_VERSION=1.0.0
APP_ENV=development
EOF
```

### 4.4 نسخ الملفين السابقين

الآن، انسخ محتوى الملفين السابقين إلى مجلد `prompts/`:

```bash
# أنشئ مجلد للملفات المرجعية
mkdir -p prompts/reference

# الصق محتوى الدليل الشامل في:
# prompts/reference/Qwen_HappyWan_Complete_Guide.md

# الصق محتوى ملفات الإطعام في:
# prompts/reference/Ready_to_Feed_Prompts.md
```

---

<a id="استراتيجية-الإطعام"></a>
## 5. استراتيجية الإطعام الأمثل

### 5.1 المبدأ الأساسي

**لا تطعم Claude Code كل شيء دفعة واحدة.** اتبع النهج التقسيمي:

```
المرحلة 1: السياق العام (5 دقائق)
   └─ إطعام: CLAUDE.md + نظرة عامة
   
المرحلة 2: التأسيس (15 دقيقة)
   └─ إطعام: المرحلة الأولى من الدليل
   
المرحلة 3: التنفيذ (60-90 دقيقة)
   └─ إطعام: المراحل 2-5 بالتتابع
   
المرحلة 4: الاختبار (30 دقيقة)
   └─ إطعام: المرحلة 6
   
المرحلة 5: النشر (20 دقيقة)
   └─ إطعام: المرحلة 7
```

### 5.2 ملف CLAUDE.md الرئيسي

أنشئ هذا الملف في جذر المشروع:

```bash
cat > CLAUDE.md << 'EOF'
# Rabit Project - Claude Code Context

## Project Overview
Rabit is an integrated AI video generation system that bridges Qwen (LLM) 
and HappyWan (Video Generation) to transform text descriptions into 
professional videos automatically.

## Tech Stack
- **Language:** Python 3.11+
- **Framework:** FastAPI (REST API)
- **AI Models:** 
  - Qwen (qwen-max, qwen-vl-max) via DashScope
  - HappyWan (happywan-prime) via DashScope
- **Database:** Redis (cache + queue), Qdrant (vector DB)
- **Task Queue:** Celery
- **Storage:** Alibaba OSS + local fallback
- **Containerization:** Docker + Docker Compose

## Architecture Pattern
**Orchestrator-Worker Pattern:**
- **Qwen** = Orchestrator (analyzes, enhances prompts, evaluates quality)
- **HappyWan** = Worker (generates videos based on enhanced prompts)
- **Pipeline** = Coordinator (orchestrates the full flow)

## Project Structure
```
rabit-project/
├── app/                      # Main application code
│   ├── __init__.py
│   ├── config.py             # Pydantic-based configuration
│   ├── models.py             # Data models (Pydantic + Enums)
│   ├── logger.py             # Structured logging (structlog)
│   ├── orchestrator.py       # Qwen integration
│   ├── generator.py          # HappyWan integration
│   ├── pipeline.py           # End-to-end pipeline
│   ├── storage.py            # Cloud storage manager
│   ├── vector_memory.py      # Vector database (Qdrant)
│   ├── cache_manager.py      # Redis cache
│   ├── cost_monitor.py       # Cost tracking
│   ├── retry_handler.py      # Retry with backoff
│   └── queue_manager.py      # Celery task queue
├── tests/                    # Test suite
├── logs/                     # Application logs
├── cache/                    # Cache files
├── temp/                     # Temporary files
├── prompts/                  # Reference documents
│   └── reference/
│       ├── Qwen_HappyWan_Complete_Guide.md
│       └── Ready_to_Feed_Prompts.md
├── main.py                   # FastAPI application
├── requirements.txt          # Python dependencies
├── .env.example              # Environment template
├── Dockerfile                # Container definition
├── docker-compose.yml        # Full stack orchestration
├── CLAUDE.md                 # This file
└── README.md                 # Project documentation
```

## Strict Rules

### Code Quality
1. **Production-Ready:** Write code that runs in production without modifications
2. **Error Handling:** Every external API call must have comprehensive error handling
3. **Async-First:** Use async/await for all I/O operations
4. **Type Safety:** Use Type Hints everywhere, Pydantic for data validation
5. **Logging:** Log at every critical decision point using structlog
6. **Testing:** Write tests alongside implementation
7. **Documentation:** Docstrings for every function and class

### API Integration
1. Always use the official `dashscope` SDK
2. Never hardcode API keys or secrets
3. Implement exponential backoff for retries (max 3 retries)
4. Handle all task states: PENDING, PROCESSING, SUCCEEDED, FAILED, CANCELLED
5. Set reasonable timeouts (300s for video generation)
6. Use asyncio.Semaphore for concurrency control

### Security
1. Never commit .env files or secrets
2. Never log API keys or sensitive data
3. Use environment variables for all configuration
4. Validate all inputs with Pydantic
5. Sanitize file paths to prevent directory traversal

### Performance
1. Use connection pooling for HTTP clients
2. Implement caching for repeated operations (Redis)
3. Batch operations when possible
4. Use async/await for concurrent processing
5. Monitor memory usage in long-running tasks

## Key Constraints

### HappyWan
- Max duration: 45 seconds per video
- Max resolution: 4K (3840x2160)
- Supports: text, image (up to 50), video (up to 10), audio (up to 10)
- Generation time: ~2 minutes for 10s @ 1080p
- Cost: $0.12/second @ 1080p

### Qwen
- qwen-max: Text analysis and prompt enhancement
- qwen-vl-max: Multimodal evaluation (video + text)
- Context window: 32K tokens
- Cost: $0.002/1K input tokens, $0.006/1K output tokens

## When Unsure
- **ASK** for clarification rather than guessing
- Check the official DashScope documentation
- Mention assumptions explicitly in comments
- Provide alternative approaches when applicable
- If an API call seems uncertain, flag it for manual review

## Testing Strategy
- Unit tests for each module (pytest + pytest-asyncio)
- Mock all external API calls in tests
- Test edge cases: empty inputs, invalid formats, timeouts
- Integration tests for API endpoints
- Aim for >80% code coverage

## Documentation Requirements
- README.md: Overview, setup, usage, API docs
- Inline comments: Explain complex logic
- Docstrings: Args, Returns, Raises for every function
- API documentation: Auto-generated via FastAPI OpenAPI
EOF
```

---

<a id="المرحلة-1"></a>
## 6. المرحلة 1: التأسيس

### 6.1 بدء جلسة Claude Code

```bash
# تأكد من وجودك في مجلد المشروع
cd rabit-project

# ابدأ Claude Code
claude
```

### 6.2 الأمر الأول: قراءة السياق

```
اقرأ الملف CLAUDE.md في جذر المشروع.

هذا هو مشروع Rabit - نظام متكامل يربط بين Qwen و HappyWan لتوليد الفيديو.

قبل أن نبدأ، أريدك أن:
1. تؤكد فهمك للبنية المعمارية (Orchestrator-Worker)
2. تلخص لي المشروع في 3-4 جمل
3. تطرح أي أسئلة توضيحية لديك قبل البدء

لا تكتب أي كود بعد. فقط أكد الفهم.
```

### 6.3 الأمر الثاني: إنشاء الهيكل الأساسي

```
ممتاز. الآن أنشئ الهيكل الأساسي للمشروع:

1. app/__init__.py - ملف فارغ
2. app/config.py - وحدة التكوين المركزية باستخدام Pydantic
   - يجب أن تقرأ من .env
   - تتضمن: APIConfig, ModelConfig, StorageConfig, RedisConfig, PerformanceConfig
   - استخدم Field مع default_factory
3. app/models.py - جميع النماذج
   - Enums: VideoResolution, VideoStyle, TaskStatus
   - Pydantic models: EnhancedPrompt, VideoGenerationRequest, VideoGenerationResponse, BatchRequest, SystemMetrics
4. app/logger.py - نظام التسجيل
   - استخدم structlog
   - أضف console + file handlers
   - دوال مساعدة: log_info, log_error, log_warning, log_debug
5. requirements.txt - جميع المتطلبات مع إصدارات محددة
6. .env.example - تأكد من وجوده وصحته

اتبع PEP 8، أضف Type Hints و Docstrings كاملة.
```

### 6.4 الأمر الثالث: التحقق من المرحلة الأولى

```
راجع ما أنشأته للتو:

1. هل جميع الملفات موجودة؟
2. هل الاستيرادات (imports) صحيحة ومتسقة؟
3. هل هناك أي أخطاء syntax؟
4. هل .env.example يحتوي على جميع المتغيرات المطلوبة؟

اعرض لي شجرة الملفات النهائية للتأكد.

إذا وجدت أي مشكلة، أصلحها الآن.
```

### 6.5 نقاط التحقق للمرحلة 1

```bash
# بعد انتهاء Claude Code، تحقق بنفسك:

# 1. تحقق من وجود الملفات
ls -la app/
ls -la requirements.txt .env.example

# 2. تحقق من syntax
python -m py_compile app/config.py
python -m py_compile app/models.py
python -m py_compile app/logger.py

# 3. تحقق من الاستيرادات
python -c "from app import config, models, logger; print('✅ OK')"
```

---

<a id="المرحلة-2"></a>
## 7. المرحلة 2: النواة الأساسية

### 7.1 الأمر الرابع: تنفيذ Orchestrator

```
الآن نفّذ app/orchestrator.py - وهو العقل المدبر للنظام:

أنشئ فئة QwenOrchestrator تحتوي على:

1. __init__:
   - تحميل API key من config
   - تهيئة dashscope

2. analyze_and_enhance_prompt(user_input, context):
   - بناء system prompt احترافي (مخرج سينمائي)
   - استدعاء Qwen API عبر dashscope.Generation.call
   - استخراج JSON من الاستجابة
   - إرجاع EnhancedPrompt object
   - معالجة أخطاء شاملة

3. _build_system_prompt(context):
   - بناء prompt ديناميكي
   - إضافة السياق إذا وُجد

4. _extract_json(text):
   - محاولة json.loads مباشرة
   - إذا فشل، استخدم regex لاستخراج JSON
   - إذا فشل كل شيء، أعد قيم افتراضية

5. evaluate_video_quality(video_url, original_prompt, enhanced_prompt):
   - استدعاء Qwen-VL API
   - تقييم الفيديو على 5 معايير
   - إرجاع قاموس التقييم

استخدم dashscope SDK الرسمي. إذا لم تكن متأكداً من استدعاء معين، 
اذكر ذلك بوضوح بدلاً من اختلاق شيء.

أضف logging في كل نقطة حرجة.
```

### 7.2 الأمر الخامس: تنفيذ Generator

```
الآن نفّذ app/generator.py - وهو العامل الذي يولّد الفيديو:

أنشئ فئة HappyWanGenerator تحتوي على:

1. __init__:
   - تحميل API key من config
   - تهيئة dashscope

2. generate_video(enhanced_prompt, reference_images, reference_videos, reference_audios):
   - بناء task_params من enhanced_prompt
   - إضافة المراجع إذا وُجدت
   - استدعاء VideoSynthesis.async_call
   - انتظار اكتمال المهمة عبر _poll_task_status
   - إرجاع VideoGenerationResponse
   - معالجة أخطاء شاملة

3. _poll_task_status(task_id, interval=5, timeout=300):
   - حلقة while True
   - استدعاء VideoSynthesis.fetch
   - التحقق من الحالة: SUCCEEDED, FAILED, CANCELLED
   - رفع TimeoutError إذا انتهت المهلة
   - asyncio.sleep(interval) بين كل فحص

4. extend_video(video_url, extension_duration):
   - تمديد فيديو موجود
   - استخدام action="extend"

5. edit_video(video_url, edit_prompt):
   - تحرير فيديو موجود
   - استخدام action="edit"

استخدم dashscope SDK. أضف logging مفصل.
```

### 7.3 الأمر السادس: التحقق من المرحلة 2

```
راجع orchestrator.py و generator.py:

1. هل جميع الدوال موجودة؟
2. هل معالجة الأخطاء شاملة؟
3. هل logging موجود في كل نقطة حرجة؟
4. هل هناك أي استدعاءات API غير مؤكدة؟

إذا كان هناك أي استدعاء غير مؤكد، اذكره بوضوح.

اعرض لي ملخصاً لما تم تنفيذه.
```

### 7.4 نقاط التحقق للمرحلة 2

```bash
# تحقق من syntax
python -m py_compile app/orchestrator.py
python -m py_compile app/generator.py

# تحقق من الاستيرادات
python -c "from app.orchestrator import QwenOrchestrator; print('✅ Orchestrator OK')"
python -c "from app.generator import HappyWanGenerator; print('✅ Generator OK')"
```

---

<a id="المرحلة-3"></a>
## 8. المرحلة 3: خط الأنابيب

### 8.1 الأمر السابع: تنفيذ Pipeline

```
الآن نفّذ app/pipeline.py - وهو المنسق الذي يجمع كل شيء:

أنشئ فئة IntegratedPipeline تحتوي على:

1. __init__:
   - إنشاء QwenOrchestrator instance
   - إنشاء HappyWanGenerator instance
   - تحميل storage_manager

2. process(request, context, evaluate=True):
   - تسجيل وقت البدء
   - إذا لم يكن enhanced_prompt موجوداً، حسّنه عبر orchestrator
   - ولّد الفيديو عبر generator
   - إذا evaluate=True، قيّم الجودة
   - احسب وقت المعالجة
   - أعد قاموس النتيجة الشامل
   - معالجة أخطاء شاملة

3. batch_process(requests, max_concurrent=5, evaluate=False):
   - استخدام asyncio.Semaphore للتحكم في التوازي
   - معالجة جميع الطلبات بشكل متوازٍ
   - معالجة الاستثناءات لكل طلب
   - إرجاع قائمة النتائج

4. iterative_improvement(request, max_iterations=3, quality_threshold=7.0):
   - حلقة تحسين تكراري
   - في كل تكرار: ولّد، قيّم، حسّن
   - استخدم weaknesses و recommendations من التقييم
   - أعد أفضل نتيجة

أضف logging مفصل في كل مرحلة.
```

### 8.2 الأمر الثامن: التحقق من المرحلة 3

```
راجع pipeline.py:

1. هل process() يتعامل مع جميع الحالات؟
2. هل batch_process() يستخدم Semaphore بشكل صحيح؟
3. هل iterative_improvement() يحسّن الوصف بناءً على التقييم؟
4. هل معالجة الأخطاء شاملة؟

اعرض لي ملخصاً لما تم تنفيذه.
```

### 8.3 نقاط التحقق للمرحلة 3

```bash
# تحقق من syntax
python -m py_compile app/pipeline.py

# تحقق من الاستيرادات
python -c "from app.pipeline import IntegratedPipeline; print('✅ Pipeline OK')"
```

---

<a id="المرحلة-4"></a>
## 9. المرحلة 4: البنية التحتية

### 9.1 الأمر التاسع: تنفيذ وحدات البنية

```
الآن نفّذ وحدات البنية التحتية الست:

1. app/storage.py - StorageManager:
   - يدعم Alibaba OSS + local fallback
   - upload_file, download_file, delete_file, list_files
   - async/await everywhere
   - معالجة أخطاء شاملة

2. app/cache_manager.py - CacheManager:
   - استخدام Redis
   - get, set, delete, get_or_set
   - TTL management
   - _generate_key باستخدام hashlib

3. app/vector_memory.py - VectorMemory:
   - استخدام Qdrant
   - store_prompt, search_similar_prompts
   - استخدام OpenAI embeddings
   - _ensure_collection

4. app/cost_monitor.py - CostCalculator:
   - HAPPYWAN_PRICING (حسب الدقة)
   - QWEN_PRICING (input/output)
   - calculate_video_cost, calculate_qwen_cost, calculate_total_cost
   - get_statistics, estimate_cost

5. app/retry_handler.py - RetryHandler:
   - execute_with_retry
   - exponential backoff + jitter
   - configurable max_retries, delays

6. app/queue_manager.py - QueueManager:
   - Celery app 

---

_Created with_ [Markdown Studios](https://www.markdownstudios.com), _The free online Markdown editor_