어플리케이션의 end-point 역할을 하는 함수는 [segment]/api 폴더의 `.api.ts`파일안에 작성합니다. <br/>
`.api.ts`에 작성한 코드는 client side의 end-point가 됩니다.

DB와 관련있는 작업, 외부 API를 호출하는 함수도 [segment]/api에 작성하지만 사용처에서는 반드시 `.api.ts`에 작성한 메서드를 호출합니다.

<br/>

### 작성방법

엔드포인트에는 비즈니스 로직을 작성하지 않으며, **반드시 Service에서 구현한 메서드를 호출**해서 사용합니다.

```typescript
export const registerTransaction = async (
  dto: RegisterTransactionRequestDto,
): Promise<EndPointResult<RegisterTransactionResponseDto>> => {
  try {
    const easypayService = new EasyPayService();
    const result = await easypayService.registerTransaction(dto);

    return {
      isSuccess: true,
      message: '결제 요청이 성공적으로 완료되었습니다.',
      data: result,
    };
  } catch (error) {
    const normalizedError = normalizeError(error);
    Logger.error(error);

    return {
      isSuccess: false,
      message: normalizedError.message,
    };
  }
};
```

<br/>


### 반환타입

모든 엔드포인트는 `/shared/lib/end-point-result.ts`에서 정의한 EndPointResult를 반환합니다.
```typescript
interface EndPointFailureResult {
  isSuccess: false;
  message: string;
}

interface EndPointSuccessWithData<TData> {
  isSuccess: true;
  message: string;
  data: TData;
}

interface EndPointSuccessWithoutData {
  isSuccess: true;
  message: string;
}

export type EndPointResult<TData = void> =
  | EndPointFailureResult
  | (TData extends void ? EndPointSuccessWithoutData : EndPointSuccessWithData<TData>);

```

<br/>

그리고 서버액션의 반환타입에 명시적으로 return 타입을 작성합니다.
```typescript
export const registerTransaction = async (
  dto: RegisterTransactionRequestDto,
): Promise<EndPointResult<RegisterTransactionResponseDto>> => { // <-- 해당부분
  try {
    //...
  } catch (error) {
    //...
  }
};
```

<br/>

엔드포인트가 data 필드를 가진 객체를 return 해야한다면 해당 data 타입은 구현 함수 위에 작성합니다.
```typescript
export interface RegisterTransactionResponseDto {
  authPageUrl: string;
}

export const registerTransaction = async (
  dto: RegisterTransactionRequestDto,
): Promise<EndPointResult<RegisterTransactionResponseDto>> => {
...
```