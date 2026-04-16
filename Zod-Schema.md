프로젝트에서는 `zod schema`를 통해 런타임 데이터 유효성 검증을 하며,  스키마에서 파생된 타입을 컴파일 타임에 사용합니다.

유안메디팜 어플리케이션에서는 다음과 같이 스키마의 이름을 정의하고 사용합니다.

<br/>

# 1. 네이밍 컨벤션

## 1.1 계층간 이동이 필요한 데이터인 경우

### 1.1.1 클라이언트 DTO와 서비스(서버)레이어에서 다루는 DTO가 다를때

- 스키마 : `[도메인]/[계층]/Schema`

- 타입 : `[도메인]/[계층]/Dto` or `[도메인]/[계층]/Entity`

client 계층에서는 `Request`라는 이름을 사용합니다.

service 계층에서는 `Service`라는 이름을 사용합니다.

<br/>

`as is`
```typescript
export const easypayPaymentApprovalRequestSchema = z
  .object({
    authorizationId: PaymentsBaseSchema.authorizationId,
    shopOrderNo: PaymentsBaseSchema.orderNo,
  })
  .transform((data) => ({
    ...data,
    shopTransactionId: getUuidWithoutHyphen(),
    approvalReqDate: getNowYYYYMMDD(),
    mallId: process.env.PAYMENTS_MID,
  }))
  .pipe(easypayPaymentApprovalSchema);

export type EasypayPaymentApprovalRequestDto = z.input<typeof easypayPaymentApprovalRequestSchema>;
export type EasypayPaymentApprovalDto = z.infer<typeof easypayPaymentApprovalRequestSchema>;
```

`to be`
```typescript
// client 계층에서 사용
export const paymentApprovalRequestSchema = z.object({
  authorizationId: PaymentsBaseSchema.authorizationId,
  shopOrderNo: PaymentsBaseSchema.orderNo,
});
export type PaymentApprovalRequestDto = z.infer<typeof paymentApprovalRequestSchema>;

// service 계층에서 사용 - do not export
const paymentApprovalServiceSchema = z.object({
  authorizationId: PaymentsBaseSchema.authorizationId,
  shopOrderNo: PaymentsBaseSchema.orderNo,
  shopTransactionId: PaymentsBaseSchema.shopTransactionId,
  approvalReqDate: PaymentsBaseSchema.approvalReqDate,
  mallId: PaymentsBaseSchema.mallId,
});
export type PaymentApprovalServiceDto = z.infer<typeof paymentApprovalServiceSchema>;

// transform 책임을 명시적으로 함수로 작성
export const toPaymentApprovalServiceDto = (
  dto: PaymentApprovalRequestDto,
): PaymentApprovalServiceDto => {
  return zodSafeParse(paymentApprovalServiceSchema, {
    ...dto,
    shopTransactionId: getUuidWithoutHyphen(),
    approvalReqDate: getNowYYYYMMDD(),
    mallId: process.env.PAYMENTS_MID as string,
  });
};
```

**as-is**에서는 **z.infer**과 **z.input**으로 공개되는 타입을 구분하고 `.transform`, `.pipe`을 체이닝을 호출하여 input에 대한 output의 스키마를 맞춰주었습니다.

하지만 이 스키마를 사용해야하는 코드를 작성하는 개발자가 내부적으로 transform이 일어나고 있다는 사실을 인지하고 있어야하며, 코드 내에서도 직관적이지 않습니다.

따라서 `to be`처럼 각 계층에서 사용하는 schema를 정의하고 transform의 책임을 명시적으로 함수로 작성합니다

<br/>

### 1.1.2 클라이언트 DTO와 서비스(서버)레이어에서 다루는 DTO가 같을 때

- 스키마 : `[도메인/Schema`

- 타입 : `[도메인]/Dto` or `[도메인]/Entity`

계층 이름을 생략합니다.

<br/>

### 1.1.3 반환 타입을 검증해야 할때

- 스키마 : `[도메인/Schema`

- 타입 : `[도메인]/Result`

결과를 검증하고 반환해야하는 경우 `Result`라는 이름을 사용합니다.
