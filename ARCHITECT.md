src/
├── app/
│   ├── layout.tsx              # Шрифт Plus Jakarta Sans, фон #ECF7F0, Toaster
│   ├── page.tsx                # Главный контроллер: переключает Seller CRM / Market
│   └── globals.css             # Стили скроллбаров для мобильных чипов
├── components/
│   ├── layout/
│   │   └── TopHeader.tsx       # Плавающая белая шапка-пилюля с переключателем ролей
│   ├── crm/
│   │   ├── KpiBentoRow.tsx     # 3 верхние бенто-карточки (142 кг / 24 кг / 310 кг)
│   │   ├── ProduceCard.tsx     # Та самая карточка с 65% фото, бейджем времени и кнопкой
│   │   └── ActionBottomSheet.tsx # Удобная шторка при клике на фото (Скидка 50% / Шеринг)
│   ├── modal/
│   │   └── AddBatchModal.tsx   # Экран 2: Форма добавления + Живой AI-прогноз справа
│   └── market/
│       └── FoodShareMarket.tsx # Экран 3: Витрина с фильтрами районов и бронью
├── data/
│   └── initialProduce.ts       # Стартовые данные с путями к твоим скачанным фото (/images/...)
├── services/
│   └── produceApi.ts           # Прослойка для завтрашнего бэкенда (пока работает на локальном стейте)
└── types/
    └── produce.ts              # Единые типы данных для всех экранов
