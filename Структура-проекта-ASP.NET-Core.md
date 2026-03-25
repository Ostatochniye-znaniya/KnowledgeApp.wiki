Схема файловой структуры проекта ASP.NET Core с пояснениями
```plaintext
KnowledgeApp
├── KnowledgeApp.API - слой взаимодействия с системы с исходящими запросами
│   ├── Contracts // DTO (Data Transfer Object — классы для передачи данных, содержат только необходимые поля для каждого случая)
│   │   ├── CreateRecommendationHistoryRequest.cs
│   │   └── CreateRecommendationHistoryResponse.cs
│   ├── Controllers // Классы контроллеров описывают методы, которые выполняются при обращении извне
│   │   └── DepartmentsController.cs
│   └── Program.cs
├── KnowledgeApp.Application // Слой сервисов, т.е. классов, выполняющих бизнес-логику приложения (какие-то конкретные запросы для компоновки данных для фронта, например)
│   ├── Services
│   │   └── DepartmentService.cs
│   └── KnowledgeApp.Application.csproj
├── KnowledgeApp.Domain // Переименовать Core слой в Domain
│   ├── Entities // Доменные сущности системы — то, на чём строится бизнес-логика
│   │   └── DepartmentModel.cs
│   └── KnowledgeApp.Core.csproj
├── KnowledgeApp.Infrastructure // Слой взаимодействия приложения с БД
│   ├── Data // Папка для миграций
│   ├── Context
│   │   └── KnowledgeTestDbContext.cs // Класс для описания структуры БД для миграций
│   ├── Entities // Сущности для описания объектов для БД (целесообразность пока под вопросом, но пусть будет)
│   │   └── Department.cs // Добавить префикс Dto
│   ├── Repositories // Классы, содержащие базовые действия для чтения и записи данных в бд
│   │   └── DepartmentRepository.cs
│   └── KnowledgeApp.DataAccess.csproj
└── KnowledgeApp.sln
```