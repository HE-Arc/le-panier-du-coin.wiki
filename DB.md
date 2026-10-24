# Schema base de donnée

```mermaid
erDiagram
    USER {
        uuid id PK
        string name
        string email UK
        string password
        string neighborhood
        text bio
        boolean is_verified
        timestamp created_at
    }

    CATEGORY {
        uuid id PK
        string title UK
    }

    ARTICLE {
        uuid id PK
        uuid seller_id FK
        uuid category_id FK
        string title
        text description
        string location
        decimal price
        string brand
        string availability
        integer views
        enum condition
        enum status
        boolean negotiable
        timestamp published_at
    }

    ARTICLE_PICTURE {
        uuid id PK
        uuid article_id FK
        string image_path
        boolean is_primary
        timestamp created_at
    }

    REVIEW {
        uuid id PK
        uuid reviewer_id FK
        uuid reviewee_id FK
        uuid article_id FK
        integer rating
        text comment
        timestamp created_at
    }

    REQUEST {
        uuid id PK
        uuid requester_id FK
        uuid category_id FK
        string title
        text description
        string location
        decimal budget
        enum status
        date target_date
        timestamp published_at
    }

    ANSWER {
        uuid id PK
        uuid request_id FK
        uuid proposer_id FK
        uuid proposed_article_id FK
        text comment
        timestamp created_at
    }

    FAVORITE {
        uuid user_id PK,FK
        uuid article_id PK,FK
        timestamp created_at
    }

    CONVERSATION {
        uuid id PK
        uuid article_id FK "nullable"
        uuid request_id FK "nullable"
        timestamp created_at
    }

    CONVERSATION_PARTICIPANT {
        uuid conversation_id PK,FK
        uuid user_id PK,FK
    }

    MESSAGE {
        uuid id PK
        uuid conversation_id FK
        uuid sender_id FK
        text body
        timestamp read_at "nullable"
        timestamp created_at
    }

    USER ||--o{ ARTICLE : sells
    CATEGORY ||--o{ ARTICLE : categorizes
    ARTICLE ||--o{ ARTICLE_PICTURE : has
    ARTICLE ||--o{ REVIEW : reviewed
    USER ||--o{ REVIEW : writes
    USER ||--o{ REVIEW : receives
    USER ||--o{ REQUEST : posts
    CATEGORY ||--o{ REQUEST : categorizes
    REQUEST ||--o{ ANSWER : receives
    USER ||--o{ ANSWER : proposes
    ARTICLE ||--o{ ANSWER : "proposed as"
    USER ||--o{ FAVORITE : favorites
    ARTICLE ||--o{ FAVORITE : "favorited by"
    USER ||--o{ CONVERSATION_PARTICIPANT : participates
    CONVERSATION ||--o{ CONVERSATION_PARTICIPANT : has
    CONVERSATION ||--o{ MESSAGE : contains
    USER ||--o{ MESSAGE : sends
    ARTICLE |o--o{ CONVERSATION : about
    REQUEST |o--o{ CONVERSATION : about
```
