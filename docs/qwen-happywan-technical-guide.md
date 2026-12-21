# النظام المتكامل: Qwen + HappyWan
## الدليل التقني الشامل لبناء نظام توليد الفيديو بالذكاء الاصطناعي

**الإصدار:** 1.0  
**التاريخ:** 21 ديسمبر 2026  
**المؤلف:** فريق البحث والتطوير  
**الترخيص:** MIT License

---

## فهرس المحتويات

1. [المرحلة الأولى: التأسيس والمتطلبات الأساسية](#المرحلة-الأولى)
2. [المرحلة الثانية: التصميم المعماري](#المرحلة-الثانية)
3. [المرحلة الثالثة: التنفيذ البرمجي](#المرحلة-الثالثة)
4. [المرحلة الرابعة: التحسين المتقدم](#المرحلة-الرابعة)
5. [المرحلة الخامسة: اعتبارات التكلفة والأداء](#المرحلة-الخامسة)
6. [المرحلة السادسة: التحديات والحلول](#المرحلة-السادسة)
7. [المقارنة الموضوعية بين النماذج](#المقارنة-الموضوعية)
8. [التطبيق الرئيسي](#التطبيق-الرئيسي)
9. [التوثيق والنشر](#التوثيق-والنشر)

---

<a id="المرحلة-الأولى"></a>
## المرحلة الأولى: التأسيس والمتطلبات الأساسية

### 1.1 المتطلبات التقنية

- **حساب مطور معتمد** على منصة "علي بابا كلاود" (Alibaba Cloud) أو منصة "Model Studio / Bailian"
- **مفاتيح API** فعّالة لكل من:
  - Qwen API (للنصوص والتحليل)
  - HappyWan API (لتوليد الفيديو)
- **بيئة تطويرية** مناسبة (Python 3.10+ مُوصى بها)
- **بنية تخزين** سحابية (مثل Alibaba OSS أو AWS S3)

### 1.2 هيكل المشروع

```
qwen_happywan_system/
├── app/
│   ├── __init__.py
│   ├── config.py
│   ├── models.py
│   ├── logger.py
│   ├── orchestrator.py
│   ├── generator.py
│   ├── pipeline.py
│   ├── storage.py
│   ├── vector_memory.py
│   ├── cache_manager.py
│   ├── cost_monitor.py
│   ├── retry_handler.py
│   └── queue_manager.py
├── tests/
│   ├── __init__.py
│   ├── test_orchestrator.py
│   ├── test_generator.py
│   └── test_pipeline.py
├── logs/
├── cache/
├── temp/
├── main.py
├── requirements.txt
├── .env.example
├── docker-compose.yml
├── Dockerfile
└── README.md
```

### 1.3 ملف المتطلبات (requirements.txt)

```txt
# Core Dependencies
dashscope>=1.20.0
openai>=1.50.0
httpx>=0.27.0
python-dotenv>=1.0.0

# Data Processing
numpy>=1.26.0
pandas>=2.2.0
pydantic>=2.5.0

# Vector Database
qdrant-client>=1.7.0
chromadb>=0.4.0

# Queue & Caching
redis>=5.0.0
celery>=5.3.0

# Monitoring & Logging
structlog>=24.1.0
prometheus-client>=0.20.0

# Testing
pytest>=8.0.0
pytest-asyncio>=0.23.0
pytest-cov>=4.1.0

# API Framework
fastapi>=0.109.0
uvicorn>=0.27.0

# File Handling
python-multipart>=0.0.6
aiofiles>=23.2.0

# Storage
oss2>=2.18.0
```

### 1.4 ملف التكوين (.env.example)

```env
# API Keys
DASHSCOPE_API_KEY=your-dashscope-api-key
OPENAI_API_KEY=your-openai-api-key

# Model Configuration
QWEN_MODEL=qwen-max
QWEN_VL_MODEL=qwen-vl-max
HAPPYWAN_MODEL=happywan-prime
HAPPYWAN_STANDARD_MODEL=happywan-standard

# Storage Configuration
STORAGE_PROVIDER=alibaba_oss
OSS_BUCKET=your-bucket-name
OSS_ENDPOINT=oss-cn-hangzhou.aliyuncs.com
OSS_ACCESS_KEY=your-access-key
OSS_ACCESS_SECRET=your-access-secret

# Redis Configuration
REDIS_URL=redis://localhost:6379/0
REDIS_PASSWORD=your-redis-password

# Queue Configuration
CELERY_BROKER_URL=redis://localhost:6379/1
CELERY_RESULT_BACKEND=redis://localhost:6379/2

# Monitoring
LOG_LEVEL=INFO
METRICS_PORT=9090

# Rate Limiting
MAX_CONCURRENT_TASKS=10
REQUEST_TIMEOUT=300
```

### 1.5 وحدة التكوين المركزية (config.py)

```python
"""
وحدة التكوين المركزية للنظام
Central Configuration Module
"""

import os
from pathlib import Path
from pydantic import BaseModel, Field
from typing import Optional
from dotenv import load_dotenv

load_dotenv()


class APIConfig(BaseModel):
    dashscope_api_key: str = Field(default_factory=lambda: os.getenv("DASHSCOPE_API_KEY"))
    openai_api_key: Optional[str] = Field(default_factory=lambda: os.getenv("OPENAI_API_KEY"))


class ModelConfig(BaseModel):
    qwen_model: str = Field(default_factory=lambda: os.getenv("QWEN_MODEL", "qwen-max"))
    qwen_vl_model: str = Field(default_factory=lambda: os.getenv("QWEN_VL_MODEL", "qwen-vl-max"))
    happywan_model: str = Field(default_factory=lambda: os.getenv("HAPPYWAN_MODEL", "happywan-prime"))
    happywan_standard_model: str = Field(default_factory=lambda: os.getenv("HAPPYWAN_STANDARD_MODEL", "happywan-standard"))


class StorageConfig(BaseModel):
    provider: str = Field(default_factory=lambda: os.getenv("STORAGE_PROVIDER", "alibaba_oss"))
    bucket: str = Field(default_factory=lambda: os.getenv("OSS_BUCKET"))
    endpoint: str = Field(default_factory=lambda: os.getenv("OSS_ENDPOINT"))
    access_key: str = Field(default_factory=lambda: os.getenv("OSS_ACCESS_KEY"))
    access_secret: str = Field(default_factory=lambda: os.getenv("OSS_ACCESS_SECRET"))


class RedisConfig(BaseModel):
    url: str = Field(default_factory=lambda: os.getenv("REDIS_URL", "redis://localhost:6379/0"))
    password: Optional[str] = Field(default_factory=lambda: os.getenv("REDIS_PASSWORD"))


class PerformanceConfig(BaseModel):
    max_concurrent_tasks: int = Field(default_factory=lambda: int(os.getenv("MAX_CONCURRENT_TASKS", "10")))
    request_timeout: int = Field(default_factory=lambda: int(os.getenv("REQUEST_TIMEOUT", "300")))
    log_level: str = Field(default_factory=lambda: os.getenv("LOG_LEVEL", "INFO"))


class AppConfig(BaseModel):
    api: APIConfig = Field(default_factory=APIConfig)
    models: ModelConfig = Field(default_factory=ModelConfig)
    storage: StorageConfig = Field(default_factory=StorageConfig)
    redis: RedisConfig = Field(default_factory=RedisConfig)
    performance: PerformanceConfig = Field(default_factory=PerformanceConfig)
    
    class Config:
        arbitrary_types_allowed = True


config = AppConfig()


def get_project_root() -> Path:
    return Path(__file__).parent.parent


def ensure_directory_exists(directory: Path) -> None:
    directory.mkdir(parents=True, exist_ok=True)


PROJECT_ROOT = get_project_root()
LOGS_DIR = PROJECT_ROOT / "logs"
CACHE_DIR = PROJECT_ROOT / "cache"
TEMP_DIR = PROJECT_ROOT / "temp"

for directory in [LOGS_DIR, CACHE_DIR, TEMP_DIR]:
    ensure_directory_exists(directory)
```

### 1.6 وحدة التسجيل (logger.py)

```python
"""
وحدة التسجيل والمراقبة
Logging and Monitoring Module
"""

import logging
import sys
from pathlib import Path
from typing import Optional
import structlog
from config import config, LOGS_DIR


def setup_logger(
    name: str = "qwen_happywan",
    level: Optional[str] = None,
    log_file: Optional[Path] = None
) -> logging.Logger:
    level = level or config.performance.log_level
    
    structlog.configure(
        processors=[
            structlog.contextvars.merge_contextvars,
            structlog.processors.add_log_level,
            structlog.processors.StackInfoRenderer(),
            structlog.dev.set_exc_info,
            structlog.processors.TimeStamper(fmt="%Y-%m-%d %H:%M:%S", utc=False),
            structlog.dev.ConsoleRenderer()
        ],
        wrapper_class=structlog.make_filtering_bound_logger(
            logging.getLevelName(level)
        ),
        context_class=dict,
        logger_factory=structlog.PrintLoggerFactory(),
        cache_logger_on_first_use=False
    )
    
    logger = logging.getLogger(name)
    logger.setLevel(getattr(logging, level.upper()))
    
    console_handler = logging.StreamHandler(sys.stdout)
    console_handler.setLevel(getattr(logging, level.upper()))
    console_formatter = logging.Formatter(
        '%(asctime)s - %(name)s - %(levelname)s - %(message)s',
        datefmt='%Y-%m-%d %H:%M:%S'
    )
    console_handler.setFormatter(console_formatter)
    logger.addHandler(console_handler)
    
    if log_file:
        file_handler = logging.FileHandler(log_file)
        file_handler.setLevel(getattr(logging, level.upper()))
        file_formatter = logging.Formatter(
            '%(asctime)s - %(name)s - %(levelname)s - %(message)s',
            datefmt='%Y-%m-%d %H:%M:%S'
        )
        file_handler.setFormatter(file_formatter)
        logger.addHandler(file_handler)
    
    return logger


logger = setup_logger(name="qwen_happywan", log_file=LOGS_DIR / "app.log")


def log_info(message: str, **kwargs):
    logger.info(message, **kwargs)


def log_error(message: str, **kwargs):
    logger.error(message, **kwargs)


def log_warning(message: str, **kwargs):
    logger.warning(message, **kwargs)


def log_debug(message: str, **kwargs):
    logger.debug(message, **kwargs)
```

---

<a id="المرحلة-الثانية"></a>
## المرحلة الثانية: التصميم المعماري

### 2.1 البنية المعمارية (System Architecture)

```
┌─────────────────────────────────────────────────────────┐
│                    طبقة المستخدم (UI/API)                │
└────────────────────────┬────────────────────────────────┘
                         │
                         ▼
┌─────────────────────────────────────────────────────────┐
│          المنسق (Orchestrator) - Qwen Model              │
│  • تحليل المدخلات  • صياغة Prompt  • اتخاذ القرار       │
└────────────────────────┬────────────────────────────────┘
                         │
            ┌────────────┼────────────┐
            ▼            ▼            ▼
    ┌──────────┐  ┌──────────┐  ┌──────────┐
    │ Worker 1 │  │ Worker 2 │  │ Worker 3 │
    │ (Text)   │  │ (Image)  │  │ (Video)  │
    └──────────┘  └──────────┘  └──────────┘
                         │
                         ▼
┌─────────────────────────────────────────────────────────┐
│              HappyWan API (Video Generation)             │
└─────────────────────────────────────────────────────────┘
                         │
                         ▼
┌─────────────────────────────────────────────────────────┐
│              طبقة التخزين والمراقبة                      │
│  • Cloud Storage  • Vector DB  • Cache  • Metrics       │
└─────────────────────────────────────────────────────────┘
```

### 2.2 وحدة النماذج (models.py)

```python
"""
وحدة النماذج والبيانات
Models and Data Structures
"""

from pydantic import BaseModel, Field
from typing import List, Optional, Dict, Any
from enum import Enum
from datetime import datetime


class VideoResolution(str, Enum):
    SD_480P = "480p"
    HD_720P = "720p"
    FHD_1080P = "1080p"
    QHD_1440P = "1440p"
    UHD_4K = "4k"


class VideoStyle(str, Enum):
    CINEMATIC = "cinematic"
    DOCUMENTARY = "documentary"
    ANIME = "anime"
    REALISTIC = "realistic"
    ARTISTIC = "artistic"
    CARTOON = "cartoon"


class TaskStatus(str, Enum):
    PENDING = "PENDING"
    PROCESSING = "PROCESSING"
    SUCCEEDED = "SUCCEEDED"
    FAILED = "FAILED"
    CANCELLED = "CANCELLED"


class EnhancedPrompt(BaseModel):
    prompt: str = Field(..., description="الوصف الرئيسي بالإنجليزية")
    negative_prompt: Optional[str] = Field(None, description="وصف ما يجب تجنبه")
    duration: int = Field(default=10, ge=5, le=45, description="مدة الفيديو بالثواني")
    resolution: VideoResolution = Field(default=VideoResolution.FHD_1080P)
    style: VideoStyle = Field(default=VideoStyle.CINEMATIC)
    fps: int = Field(default=24, ge=12, le=60)
    seed: Optional[int] = Field(None, description="Seed للتكرارية")
    
    class Config:
        use_enum_values = True


class VideoGenerationRequest(BaseModel):
    user_input: str = Field(..., description="مدخل المستخدم الأصلي")
    reference_images: Optional[List[str]] = Field(None, description="صور مرجعية")
    reference_videos: Optional[List[str]] = Field(None, description="مقاطع مرجعية")
    reference_audios: Optional[List[str]] = Field(None, description="ملفات صوتية مرجعية")
    enhanced_prompt: Optional[EnhancedPrompt] = Field(None, description="وصف محسن مسبقاً")
    
    class Config:
        arbitrary_types_allowed = True


class VideoGenerationResponse(BaseModel):
    task_id: str = Field(..., description="معرف المهمة")
    status: TaskStatus = Field(..., description="حالة المهمة")
    video_url: Optional[str] = Field(None, description="رابط الفيديو المُولَّد")
    thumbnail_url: Optional[str] = Field(None, description="رابط الصورة المصغرة")
    duration: Optional[float] = Field(None, description="المدة الفعلية")
    resolution: Optional[str] = Field(None, description="الدقة الفعلية")
    file_size: Optional[int] = Field(None, description="حجم الملف بالبايت")
    created_at: datetime = Field(default_factory=datetime.now)
    completed_at: Optional[datetime] = Field(None)
    error_message: Optional[str] = Field(None)
    metadata: Dict[str, Any] = Field(default_factory=dict)


class BatchRequest(BaseModel):
    requests: List[VideoGenerationRequest] = Field(..., description="قائمة الطلبات")
    priority: int = Field(default=5, ge=1, le=10, description="الأولوية")


class SystemMetrics(BaseModel):
    total_requests: int = Field(default=0)
    successful_requests: int = Field(default=0)
    failed_requests: int = Field(default=0)
    average_processing_time: float = Field(default=0.0)
    total_video_duration: float = Field(default=0.0)
    total_cost: float = Field(default=0.0)
    active_tasks: int = Field(default=0)
    last_updated: datetime = Field(default_factory=datetime.now)
```

---

<a id="المرحلة-الثالثة"></a>
## المرحلة الثالثة: التنفيذ البرمجي

### 3.1 وحدة المنسق (orchestrator.py)

```python
"""
وحدة المنسق الرئيسية
Main Orchestrator Module
"""

import asyncio
import json
from typing import Dict, Any, Optional, List
from datetime import datetime
import dashscope
from dashscope import Generation, VideoSynthesis
from config import config
from models import (
    EnhancedPrompt, VideoGenerationRequest, VideoGenerationResponse,
    VideoResolution, VideoStyle, TaskStatus
)
from logger import log_info, log_error, log_warning


class QwenOrchestrator:
    """منسق Qwen لتحليل وتحسين الأوصاف"""
    
    def __init__(self):
        self.api_key = config.api.dashscope_api_key
        self.model = config.models.qwen_model
        self.vl_model = config.models.qwen_vl_model
        dashscope.api_key = self.api_key
    
    async def analyze_and_enhance_prompt(
        self,
        user_input: str,
        context: Optional[Dict[str, Any]] = None
    ) -> EnhancedPrompt:
        try:
            system_prompt = self._build_system_prompt(context)
            
            response = Generation.call(
                model=self.model,
                messages=[
                    {"role": "system", "content": system_prompt},
                    {"role": "user", "content": user_input}
                ],
                result_format='message',
                temperature=0.7,
                top_p=0.9
            )
            
            if response.status_code == 200:
                content = response.output.choices[0].message.content
                enhanced_data = self._extract_json(content)
                
                enhanced_prompt = EnhancedPrompt(
                    prompt=enhanced_data.get("prompt", ""),
                    negative_prompt=enhanced_data.get("negative_prompt"),
                    duration=enhanced_data.get("duration", 10),
                    resolution=VideoResolution(enhanced_data.get("resolution", "1080p")),
                    style=VideoStyle(enhanced_data.get("style", "cinematic")),
                    fps=enhanced_data.get("fps", 24),
                    seed=enhanced_data.get("seed")
                )
                
                log_info("تم تحسين الوصف بنجاح", original=user_input[:50])
                return enhanced_prompt
            else:
                log_error("فشل استدعاء Qwen", error=response.message)
                raise Exception(f"Qwen API Error: {response.message}")
        
        except Exception as e:
            log_error("خطأ في تحليل الوصف", error=str(e))
            raise
    
    def _build_system_prompt(self, context: Optional[Dict[str, Any]] = None) -> str:
        base_prompt = """أنت مخرج سينمائي خبير ومهندس prompts محترف. مهمتك:

1. تحليل طلب المستخدم بدقة واستخلاص:
   - الشخصيات والعناصر الرئيسية
   - البيئة والمكان
   - الإضاءة والأجواء
   - الحركة وحركة الكاميرا
   - المشاعر والأجواء العامة

2. صياغة وصف سينمائي احترافي بالإنجليزية يتضمن:
   - تفاصيل بصرية دقيقة
   - مصطلحات سينمائية مناسبة
   - تسلسل منطقي للأحداث
   - إشارات للأسلوب البصري

3. تحديد المعلمات التقنية:
   - المدة المناسبة (5-45 ثانية)
   - الدقة (480p, 720p, 1080p)
   - النمط البصري
   - معدل الإطارات

4. اقتراح negative prompt لتجنب العناصر غير المرغوبة

أعد الإجابة بصيغة JSON فقط بدون أي نص إضافي:
{
  "prompt": "وصف سينمائي مفصل بالإنجليزية",
  "negative_prompt": "عناصر يجب تجنبها",
  "duration": 10,
  "resolution": "1080p",
  "style": "cinematic",
  "fps": 24,
  "seed": null
}"""
        
        if context:
            base_prompt += f"\n\nسياق إضافي:\n{json.dumps(context, ensure_ascii=False, indent=2)}"
        
        return base_prompt
    
    def _extract_json(self, text: str) -> Dict[str, Any]:
        try:
            return json.loads(text)
        except json.JSONDecodeError:
            import re
            json_match = re.search(r'\{[\s\S]*\}', text)
            if json_match:
                try:
                    return json.loads(json_match.group())
                except json.JSONDecodeError:
                    pass
            
            log_warning("فشل استخراج JSON، استخدام قيم افتراضية")
            return {
                "prompt": text,
                "duration": 10,
                "resolution": "1080p",
                "style": "cinematic",
                "fps": 24
            }
    
    async def evaluate_video_quality(
        self,
        video_url: str,
        original_prompt: str,
        enhanced_prompt: EnhancedPrompt
    ) -> Dict[str, Any]:
        try:
            evaluation_prompt = f"""قيّم هذا الفيديو بناءً على المعايير التالية:

الوصف الأصلي: {original_prompt}
الوصف المحسن: {enhanced_prompt.prompt}

معايير التقييم (من 1 إلى 10):
1. التطابق مع الوصف (Prompt Adherence)
2. الجودة البصرية (Visual Quality)
3. سلاسة الحركة (Motion Smoothness)
4. الاتساق الزمني (Temporal Consistency)
5. الجودة العامة (Overall Quality)

أعد الإجابة بصيغة JSON:
{{
  "prompt_adherence": 8,
  "visual_quality": 9,
  "motion_smoothness": 8,
  "temporal_consistency": 7,
  "overall_quality": 8,
  "strengths": ["نقاط القوة"],
  "weaknesses": ["نقاط الضعف"],
  "recommendations": ["توصيات للتحسين"]
}}"""
            
            response = Generation.call(
                model=self.vl_model,
                messages=[
                    {"role": "system", "content": "أنت خبير في تقييم جودة الفيديو بالذكاء الاصطناعي."},
                    {"role": "user", "content": [
                        {"video": video_url},
                        {"text": evaluation_prompt}
                    ]}
                ],
                result_format='message'
            )
            
            if response.status_code == 200:
                content = response.output.choices[0].message.content
                return self._extract_json(content)
            else:
                return {"error": response.message}
        
        except Exception as e:
            log_error("خطأ في تقييم الفيديو", error=str(e))
            return {"error": str(e)}


class HappyWanGenerator:
    """مولد الفيديو HappyWan"""
    
    def __init__(self):
        self.api_key = config.api.dashscope_api_key
        self.model = config.models.happywan_model
        dashscope.api_key = self.api_key
    
    async def generate_video(
        self,
        enhanced_prompt: EnhancedPrompt,
        reference_images: Optional[List[str]] = None,
        reference_videos: Optional[List[str]] = None,
        reference_audios: Optional[List[str]] = None
    ) -> VideoGenerationResponse:
        try:
            task_params = {
                "model": self.model,
                "prompt": enhanced_prompt.prompt,
                "duration": enhanced_prompt.duration,
                "resolution": enhanced_prompt.resolution,
                "fps": enhanced_prompt.fps
            }
            
            if enhanced_prompt.negative_prompt:
                task_params["negative_prompt"] = enhanced_prompt.negative_prompt
            
            if enhanced_prompt.seed:
                task_params["seed"] = enhanced_prompt.seed
            
            if reference_images:
                task_params["reference_im

---

_Created with_ [Markdown Studios](https://www.markdownstudios.com), _The free online Markdown editor_