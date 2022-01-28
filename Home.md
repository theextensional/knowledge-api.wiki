Welcome to the django_knowledge wiki!

## Кодирование пути в пространстве имен

При использовании запросов API с пространством имен убедитесь, что `NAMESPACE/PATH` имеет URL-кодировку.
Например, `/` представлен как `%2F`:

```
GET /api/v4/diaspora%2Fdiaspora
```
