Client side에서 호출하는 모든 Next.js **Server action**은 segment/api 폴더의 `.api.ts`파일안에 작성합니다. <br/>
`.api.ts`에 작성한 코드는 client의 end-point가 됩니다.

<br/>

### 작성방법

Server action에는 비즈니스 로직을 작성하지 않으며, **반드시 Service에서 구현한 메서드를 호출**해서 사용합니다.

```typescript
export const registerTransaction = async (
  dto: RegisterTransactionRequestDto,
): Promise<ServerActionResult<RegisterTransactionResponseDto>> => {
  try {
    const easypayService = new EasyPayService();
    const result = await easypayService.registerTransaction(dto);

    return {
      isSuccess: true,
      message: '결제 요청이 성공적으로 완료되었습니다.',
      data: result,
    };
  } catch (error) {
    return {
      isSuccess: false,
      message: '결제 요청에 실패했습니다.',
    };
  }
};
```

<br/>


### 반환타입

모든 서버액션은 `/shared/model/server-action.ts`에서 정의한 ServerActionResult를 반환합니다.
```typescript
interface ServerActionFailureResult {
  isSuccess: false;
  message: string;
}

interface ServerActionSuccessWithData<TData> {
  isSuccess: true;
  message: string;
  data: TData;
}

interface ServerActionSuccessWithoutData {
  isSuccess: true;
  message: string;
}

export type ServerActionResult<TData = void> =
  | ServerActionFailureResult
  | (TData extends void ? ServerActionSuccessWithoutData : ServerActionSuccessWithData<TData>);

```
<br/>
그리고 서버액션의 반환타입에 명시적으로 return 타입을 작성해야합니다.
```typescript
export const registerTransaction = async (
  dto: RegisterTransactionRequestDto,
): Promise<ServerActionResult<RegisterTransactionResponseDto>> => { // <-- 해당부분
  try {
    //...
  } catch (error) {
    //...
  }
};
```

<br/>

서버액션이 data 필드를 가진 객체를 return 해야한다면 해당 data 타입은 구현 함수위에 작성해야합니다. (type은 장소가 아니다)
```typescript
export interface RegisterTransactionResponseDto {
  authPageUrl: string;
}

export const registerTransaction = async (
  dto: RegisterTransactionRequestDto,
): Promise<ServerActionResult<RegisterTransactionResponseDto>> => {
  try {
```