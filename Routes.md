# Users

Este módulo gerencia os usuários da aplicação, permitindo criar, listar, atualizar e deletar usuários, além de buscar informações detalhadas de um usuário.

---

### GET `/users`

**Descrição:** Lista todos os usuários.

* **Resposta:**

  * **Status:** 200 OK

  * **Body:**

    ```json
    {
      "data": [
        {
          "id": "uuid",
          "name": "Nome do usuário",
          "email": "email@exemplo.com",
          "photo": {
            "id": "uuid",
            "url": "https://example.com/photo.jpg"
          },
          "createdAt": "2025-01-01T00:00:00.000Z",
          "updatedAt": "2025-01-01T00:00:00.000Z"
        }
      ]
    }
    ```

---

### GET `/users/:id`

**Descrição:** Busca os detalhes de um usuário específico.

* **URL Params:**

  * **id:** UUID do usuário.

* **Resposta:**

  * **Status:** 200 OK

  * **Body:**

    ```json
    {
      "data": {
        "id": "uuid",
        "name": "Nome do usuário",
        "email": "email@exemplo.com",
        "photo": {
          "id": "uuid",
          "url": "https://example.com/photo.jpg"
        },
        "createdAt": "2025-01-01T00:00:00.000Z",
        "updatedAt": "2025-01-01T00:00:00.000Z"
      }
    }
    ```

---

### POST `/users`

**Descrição:** Cria um novo usuário.

* **Headers:**

  `Content-Type: application/json`

* **Body:**

  ```json
  {
    "name": "Nome do usuário",
    "email": "email@exemplo.com",
    "password": "senha_secreta",
    "photoId": "uuid"
  }
  ```

* **Resposta:**

  * **Status:** 201 Created

  * **Body:**

    ```json
    {
      "data": {
        "id": "uuid",
        "name": "Nome do usuário",
        "email": "email@exemplo.com",
        "photo": {
          "id": "uuid",
          "url": "https://example.com/photo.jpg"
        },
        "createdAt": "2025-01-01T00:00:00.000Z"
      }
    }
    ```

---

### PATCH `/users/:id`

**Descrição:** Atualiza um usuário existente.

* **URL Params:**

  * **id:** UUID do usuário.

* **Body:**

  ```json
  {
    "name": "Novo nome do usuário",
    "email": "novoemail@exemplo.com",
    "photoId": "uuid"
  }
  ```

* **Resposta:**

  * **Status:** 200 OK

  * **Body:**

    ```json
    {
      "message": "User #uuid was updated"
    }
    ```

---

### DELETE `/users/:id`

**Descrição:** Remove um usuário.

* **URL Params:**

  * **id:** UUID do usuário.

* **Resposta:**

  * **Status:** 200 OK

  * **Body:**

    ```json
    {
      "message": "User #uuid was deleted"
    }
    ```

# Destinations

Este módulo gerencia os destinos, permitindo criar, listar, atualizar e deletar destinos, além de buscar informações detalhadas de um destino.

---

### POST `/destinations`

**Descrição:** Cria um novo destino.

* **Headers:**

  `Content-Type: application/json`

* **Body:**

  ```json
  {
    "name": "Nome do destino",
    "target": "Alvo do destino",
    "descriptiveText": "Descrição detalhada",
    "photos": ["photo1.jpg", "photo2.jpg"]
  }
  ```

* **Resposta:**

  * **Status:** 201 Created

  * **Body:**

    ```json
    {
      "data": {
        "id": "uuid",
        "name": "Nome do destino",
        "target": "Alvo do destino",
        "descriptiveText": "Descrição detalhada",
        "photos": ["photo1.jpg", "photo2.jpg"]
      }
    }
    ```

---

### GET `/destinations`

**Descrição:** Lista todos os destinos.

* **Query Params:**

  * **name (opcional):** Filtra destinos pelo nome.

* **Resposta:**
  
  * **Status:** 200 OK

  * **Body:**

    ```json
    {
      "data": [
        {
          "id": "uuid",
          "name": "Nome do destino",
          "target": "Alvo do destino",
          "descriptiveText": "Descrição detalhada",
          "photos": ["photo1.jpg", "photo2.jpg"]
        }
      ]
    }
    ```

---

### GET `/destinations/:id`

**Descrição:** Busca os detalhes de um destino específico pelo ID.

* **URL Params:**

  * **id:** UUID do destino.

* **Resposta:**

  * **Status:** 200 OK

  * **Body:**

    ```json
    {
      "data": {
        "id": "uuid",
        "name": "Nome do destino",
        "target": "Alvo do destino",
        "descriptiveText": "Descrição detalhada",
        "photos": ["photo1.jpg", "photo2.jpg"]
      }
    }
    ```

---

### PATCH `/destinations/:id`

**Descrição:** Atualiza um destino existente.

* **URL Params:**
  
  * **id:** UUID do destino.

* **Body:**

  ```json
  {
    "name": "Novo nome do destino"
  }
  ```

* **Resposta:**

  * **Status:** 200 OK

  * **Body:**
  
    ```json
    {
      "message": "Destination #uuid was updated"
    }
    ```

---

### DELETE `/destinations/:id`

**Descrição:** Remove um destino.

* **URL Params:**

  * **id:** UUID do destino.

* **Resposta:**

  * **Status:** 200 OK

  * **Body:**

  ```json
  {
    "message": "Destination #uuid was deleted"
  }
  ```

# Testimonials

Este módulo gerencia os depoimentos da aplicação, permitindo criar, listar, atualizar e deletar depoimentos, além de buscar informações detalhadas de um depoimento específico.

---

### GET `/testimonials`

**Descrição:** Lista todos os depoimentos.

* **Resposta:**

  * **Status:** 200 OK

  * **Body:**

    ```json
    {
      "data": [
        {
          "id": "uuid",
          "userId": "uuid",
          "testimonial": "Texto do depoimento",
          "createdAt": "2025-01-01T00:00:00.000Z",
          "updatedAt": "2025-01-01T00:00:00.000Z",
          "deletedAt": null
        }
      ]
    }
    ```

---

### GET `/testimonials/:id`

**Descrição:** Busca os detalhes de um depoimento específico.

* **URL Params:**

  * **id:** UUID do depoimento.

* **Resposta:**

  * **Status:** 200 OK

  * **Body:**

    ```json
    {
      "data": {
        "id": "uuid",
        "userId": "uuid",
        "testimonial": "Texto do depoimento",
        "createdAt": "2025-01-01T00:00:00.000Z",
        "updatedAt": "2025-01-01T00:00:00.000Z",
        "deletedAt": null
      }
    }
    ```

---

### POST `/testimonials`

**Descrição:** Cria um novo depoimento.

* **Headers:**

  `Content-Type: application/json`

* **Body:**

  ```json
  {
    "userId": "uuid",
    "testimonial": "Texto do depoimento"
  }
  ```

* **Resposta:**

  * **Status:** 201 Created

  * **Body:**

    ```json
    {
      "data": {
        "id": "uuid",
        "userId": "uuid",
        "testimonial": "Texto do depoimento",
        "createdAt": "2025-01-01T00:00:00.000Z",
        "updatedAt": "2025-01-01T00:00:00.000Z"
      }
    }
    ```

---

### PATCH `/testimonials/:id`

**Descrição:** Atualiza um depoimento existente.

* **URL Params:**

  * **id:** UUID do depoimento.

* **Body:**

  ```json
  {
    "testimonial": "Texto atualizado do depoimento"
  }
  ```

* **Resposta:**

  * **Status:** 200 OK

  * **Body:**

    ```json
    {
      "message": "Testimonial #uuid was updated"
    }
    ```

---

### DELETE `/testimonials/:id`

**Descrição:** Remove um depoimento.

* **URL Params:**

  * **id:** UUID do depoimento.

* **Resposta:**

  * **Status:** 200 OK

  * **Body:**

    ```json
    {
      "message": "Testimonial #uuid was deleted"
    }
    ```

---

### GET `/testimonials/random`

**Descrição:** Retorna 3 depoimentos aleatórios.

* **Resposta:**

  * **Status:** 200 OK

  * **Body:**

    ```json
    {
      "data": [
        {
          "id": "uuid",
          "userId": "uuid",
          "testimonial": "Texto do depoimento",
          "createdAt": "2025-01-01T00:00:00.000Z",
          "updatedAt": "2025-01-01T00:00:00.000Z"
        },
        ...
      ]
    }
