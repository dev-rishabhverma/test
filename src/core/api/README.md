# API Services

This folder contains API service wrappers built on top of `BaseApiService`.

Each service extends `BaseApiService` and exposes typed convenience methods for your backend endpoints.

## Example usage

```ts
import { BaseApiService } from './base.api'

class UserApi extends BaseApiService {
  constructor() {
    super('/user')
  }

  async getUser() {
    return this.get<User>('/profile')
  }
}

export const userApi = new UserApi()
```

## Notes

- Adjust import paths depending on where you use the services.
- `BaseApiService` provides methods like `get`, `post`, `patch`, etc., that return a typed `ApiResponse<T>`.
- Keep services small and focused (one service per resource).
