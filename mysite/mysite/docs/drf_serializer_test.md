```python
from posts.models import Category, Topic, Post
from posts.serializers import TopicSerializer, PostSimpleSerializer, CategorySerializer
from django.contrib.auth.models import User
from rest_framework.renderers import JSONRenderer
import io
```

## 1:`TopicSerializer`

#### 1.1. Przygotowanie danych testowych

```python
test_category, _ = Category.objects.get_or_create(
    name="Backend Development",
    defaults={"description": "Wszystko o logice po stronie serwera"}
)
```

#### 1.2. Serializacja 

```python
sample_topic, _ = Topic.objects.get_or_create(name="Wprowadzenie do DRF", category=test_category)

topic_serializer_instance = TopicSerializer(sample_topic)
print(topic_serializer_instance.data)
```

{'id': 3, 'name': 'Wprowadzenie do DRF', 'category': {'id': 6, 'name': 'Backend Development', 'description': 'Wszystko o logice po stronie serwera'}, 'created': '2025-11-07T10:23:01.948237Z'}

#### 1.3. Deserializacja

```python
new_topic_data = {"name": "Zaawansowane Django", "category_id": test_category.id}
topic_deserializer = TopicSerializer(data=new_topic_data)

topic_deserializer.is_valid(raise_exception=True)
created_topic = topic_deserializer.save()

print(TopicSerializer(created_topic).data)
```

{'id': 4, 'name': 'Zaawansowane Django', 'category': {'id': 6, 'name': 'Backend Development', 'description': 'Wszystko o logice po stronie serwera'}, 'created': '2025-11-07T10:24:14.499233Z'}


### Sekcja 2: `PostSimpleSerializer`

#### 2.1. Przygotowanie użytkownika i powiązanych danych

```python
author_user = User.objects.first()
if not author_user:
    author_user = User.objects.create_superuser(username="andrii", password="Qdd44K1F")

related_topic = Topic.objects.first()
```

#### 2.2. Tworzenie nowego Posta

```python
post_data_to_create = {
    "title": "unikalny mega super tytuł posta",
    "text": "jakis tam tekst ",
    "slug": "mega-slug-posta",
    "topic_id": related_topic.id,
}

post_create_serializer = PostSimpleSerializer(data=post_data_to_create)
post_create_serializer.is_valid(raise_exception=True)

created_post = post_create_serializer.save(created_by_id=author_user.id)

print(post_create_serializer.data)
```

{'id': 3, 'title': 'unikalny mega super tytuł posta', 'text': 'jakis tam tekst ', 'slug': 'mega-slug-posta', 'topic_id': 2, 'created_by_id': 1, 'created_at': '2025-11-07T10:25:53.178866Z', 'updated_at': '2025-11-07T10:25:53.178887Z'}

#### 2.3. aktualizacja Posta

```python
patch_data = {"title": "jeszcze lepszy mega super tytuł"}

post_update_serializer = PostSimpleSerializer(instance=created_post, data=patch_data, partial=True)
post_update_serializer.is_valid(raise_exception=True)
post_after_update = post_update_serializer.save()

print(post_update_serializer.data)
```

{'id': 3, 'title': 'jeszcze lepszy mega super tytuł', 'text': 'jakis tam tekst ', 'slug': 'mega-slug-posta', 'topic_id': 2, 'created_by_id': 1, 'created_at': '2025-11-07T10:25:53.178866Z', 'updated_at': '2025-11-07T10:28:17.781272Z'}
>>> 