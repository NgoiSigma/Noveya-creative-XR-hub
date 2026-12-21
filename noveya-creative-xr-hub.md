noveya-creative-xr-hub/
├── README.md                        # Описание, лицензии, сборка WP/WebGL
├── LICENSE                          # MIT (код/конфиги)
├── docs/
│   ├── ARCHITECTURE.md              # Hub A (канон/сканы) -> Hub B (витрина/ремикс)
│   ├── PRIVACY_AND_SCANS.md         # Анонимизация сканов, согласия, видео-ТБ
│   └── WORKSHOP_PIPELINE.md         # 3D-скан -> .glb -> примерка -> печать/ЧПУ
├── web-xr/
│   ├── wp-tattoo-viewer.html        # Лёгкий прототип страницы для WordPress (.glb + слои)
│   └── metadata-schema.json         # Карточка 3D-модели и анатомической зоны
├── unity-xr/
│   ├── NoveyaResonanceWorld.unity   # Текстовый гайд/плейсхолдер сборки сцены
│   └── XRBridgeAPI.cs               # Мост к локальному API (по аналогии с примером)
├── ops/
│   └── time_log_template.csv        # Ручной/алгоритмический учёт сессий и станков
└── assets/
    └── samples/                     # Обезличенные тестовые модели (.glb) и текстуры
