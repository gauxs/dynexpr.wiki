Let's compare the 3 ways using which we can generate expression for DynamoDB:

1. plain string expression
2. [expression](https://pkg.go.dev/github.com/aws/aws-sdk-go-v2/feature/dynamodb/expression#section-documentation) package provided by AWS SDK
3. [dynexpr](https://github.com/gauxs/dynexpr)

We will compare these 3 ways based on the following criteria:

1. Ease of use
2. Readability
3. Maintainability

<details>

<summary>
*** We will use the following `Person` model for our comparison ***
</summary>

```go
package model

import (
    "time"
)

type BankAccountType int

const (
    SAVINGS BankAccountType = iota
    CURRENT
)

type BankAccount struct {
    BankAccountNumber *int             `json:"bank_account_number,omitempty" dynamodbav:"bank_account_number,omitempty"`
    AccountType       *BankAccountType `json:"account_type,omitempty" dynamodbav:"account_type,omitempty"`
}

type BankDetails struct {
    Accounts *[]*BankAccount `json:"accounts,omitempty" dynamodbav:"accounts,numberset,omitempty,omitemptyelem"` // This will be a set in DDB
    }

type Child struct {
    Name *string    `json:"name,omitempty" dynamodbav:"name,omitempty"`
    DOB  *time.Time `json:"dob,omitempty" dynamodbav:"dob,omitempty"`
}

type FamilyDetail struct {
    Children  *[]*Child `json:"children,omitempty" dynamodbav:"children,omitempty,omitemptyelem"` // This will be a list
    IsMarried *bool     `json:"is_married,omitempty" dynamodbav:"is_married,omitempty"`
}

// dynexpr:generate
type Person struct {
    PK            *string       `json:"pk,omitempty" dynamodbav:"pk,omitempty" dynexpr:"partitionKey"`
    SK            *string       `json:"sk,omitempty" dynamodbav:"sk,omitempty" dynexpr:"sortKey"`
    Name          *string       `json:"name,omitempty" dynamodbav:"name,omitempty"`
    BankDetails   *BankDetails  `json:"bank_details,omitempty" dynamodbav:"bank_details,omitempty"`
    FamilyDetails *FamilyDetail `json:"family_details,omitempty" dynamodbav:"family_details,omitempty"`
    PhoneNos      *[]*string    `json:"phone_nos,omitempty" dynamodbav:"phone_nos,omitempty,omitemptyelem"` // This will be a list
}
```

</details>

# Approach I: Plain string expression

Suppose we want to perform follwoing operation on the above `Person` model:

1. Partition key value is equal to `PartionValue`
2. Sort key value begins with `SortKeyPrefix`
3. Name beings with `NamePrefix`

The expression for the above operation will be:

1. Key Condition Expression: `(#1 = :1) AND (begins_with (#2, :2))"`
2. Condition Expression: `begins_with (#0, :0)`
3. Atribute Values: `{":0":{"B":null,"BOOL":null,"BS":null,"L":null,"M":null,"N":null,"NS":null,"NULL":null,"S":"NamePrefix","SS":null},":1":{"B":null,"BOOL":null,"BS":null,"L":null,"M":null,"N":null,"NS":null,"NULL":null,"S":"PartionValue","SS":null},":2":{"B":null,"BOOL":null,"BS":null,"L":null,"M":null,"N":null,"NS":null,"NULL":null,"S":"SortKeyPrefix","SS":null}}`

We can see that expression on only 3 attributes requires us to maintain large amount of text and the scope of error increases with this approach. `Ease of use` is reduced because of writing long expression which also reduces `Readability`. `Maintainability` becomes very hard when we have to modify our expression.

# Approach II: AWS SDK expression package

When using [expression package](https://pkg.go.dev/github.com/aws/aws-sdk-go-v2/feature/dynamodb/expression#section-documentation)
