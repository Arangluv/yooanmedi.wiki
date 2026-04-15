### 클라이언트 진입점에서 try - catch를 사용합니다.
코드의 관점에서 기능을 사용하기 위한 진입점은 `*.service.ts`에 정의된 구현체의 메서드들이지만
클라이언트 관점에서의 진입점(end-point)은 `.api.ts`에 정의된 메서드들입니다.

따라서 `*.service.ts` 구현체의 메서드 내부에서 try-catch를 사용하는것이 아닌 클라이언트 최초 진입점인 곳에 `try-catch`를 사용합니다.

<br/>

### 구조화된 에러반환 및 로깅
진입점의 catch 블록에서 `shared/model/errors`에 작성한 `nomalizeError()`와 `shared/model/logger`에 작성한 `Logger`의 정적 메서드를 사용합니다

```typescript
  try {
    //..
  } catch (error) {
    const normalizedError = normalizeError(error);
    Logger.error(error);

    return failure(normalizedError.message);
  }
``` 

`nomalize-error.ts`
```typescript
export const normalizeError = (error: unknown): ErrorResponse => {
  if (error instanceof ZodParseError) {
    return {
      code: error.code,
      message: error.getClientMessage(),
    };
  }

  if (error instanceof BusinessLogicError) {
    return {
      code: error.code,
      message: error.getClientMessage(),
    };
  }

  if (error instanceof SystemError) {
    return {
      code: error.code,
      message: error.getClientMessage(),
    };
  }
//..
```
`normalizeError()`는 사용자에게 노출되면 안되는 민감한 에러메세지를 숨기고 사용자에 친숙한 에러메시지를 반환하며 <br/>
`Logger`는 개발자가 문제를 빠르게 파악하기 위한 정보를 서버에 logging합니다.