# Lab 8 GraphQL

## 1. Base questions

### 1.1 All categories

```graphql
query {
  allCategories {
    id
    name
    description
  }
}
```

### 1.2 Categories by ID

```graphql
query {
  categoryById(id: 2) {
    id
    name
    description
  }
}
```

### 1.3 All Topics

```graphql
query {
  allTopics {
    id
    name
    created
    category {
      id
      name
    }
  }
}
```

### 1.4 Topic by ID

```graphql
query {
  topicById(id: 2) {
    id
    name
    created
    category {
      id
      name
      description
    }
  }
}
```

### 1.5 aLL pOSTS

```graphql
query {
  allPosts {
    id
    title
    text
    slug
    createdAt
    updatedAt
    topic {
      id
      name
      category {
        id
        name
      }
    }
    createdBy {
      id
      username
    }
  }
}
```

### 1.6 Post by ID

```graphql
query {
  postById(id: 2) {
    id
    title
    text
    slug
    createdAt
    updatedAt
    topic {
      id
      name
    }
    createdBy {
      id
      username
    }
  }
}
```

### 1.7 All posts with  title (`q`)

```graphql
query {
  allPosts(q: "django") {
    id
    title
    slug
  }
}
```

---

## 2. Additional

### 2.1 Categories with (`categoriesByName`) in name

```graphql
query {
  categoriesByName(substr: "mega") {
    id
    name
    description
  }
}
```

### 2.2 Topics with a part of the (`topicsByName`)

```graphql
query {
  topicsByName(substr: "mega") {
    id
    name
    created
    category {
      id
      name
    }
  }
}
```

### 2.3 Number of posts other user (`postsCountByUser`)

```graphql
query {
  postsCountByUser(userId: 1)
}
```

---

## 3. Mutations for posts `Post`

### 3.1 Create POST (`createPost`)

```graphql
mutation {
  createPost(
    title: "Mega new post GraphQL"
    text: "New post description"
    slug: "mega-post-graphql"
    topicId: 1
    createdById: 1
  ) {
    post {
      id
      title
      slug
      createdAt
      topic {
        id
        name
      }
      createdBy {
        id
        username
      }
    }
  }
}
```

### 3.2 Edit POST (`updatePost`)

```graphql
mutation {
  updatePost(
    id: 1
    title: "UPdate title"
    text: "New mega description"
    slug: "new-desc-post"
  ) {
    post {
      id
      title
      text
      slug
      updatedAt
      topic {
        id
        name
      }
    }
  }
}
```

### 3.3 Delete post (`deletePost`)

```graphql
mutation {
  deletePost(id: 1) {
    ok
  }
}
```