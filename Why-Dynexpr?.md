Let's compare the 3 ways using which we can generate expression for DynamoDB:

1. plain string expression
2. [expression package](https://pkg.go.dev/github.com/aws/aws-sdk-go-v2/feature/dynamodb/expression#section-documentation) provided by AWS SDK
3. [dynexpr](https://github.com/gauxs/dynexpr)

<details>

<summary>
---------------------------------------------------------------------- Person Model ----------------------------------------------------------------------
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

# Plain string expression

Suppose we want to perform follwoing operation on the above `Person` model:

1. Partition key value is equal to `PartionValue`
2. Sort key value begins with `SortKeyPrefix`
3. Name beings with `NamePrefix`

The expression for the above operation will be:

1. Key Condition Expression: `(#1 = :1) AND (begins_with (#2, :2))`
2. Condition Expression: `begins_with (#0, :0)`
3. Atribute Values: `{":0":{"B":null,"BOOL":null,"BS":null,"L":null,"M":null,"N":null,"NS":null,"NULL":null,"S":"NamePrefix","SS":null},":1":{"B":null,"BOOL":null,"BS":null,"L":null,"M":null,"N":null,"NS":null,"NULL":null,"S":"PartionValue","SS":null},":2":{"B":null,"BOOL":null,"BS":null,"L":null,"M":null,"N":null,"NS":null,"NULL":null,"S":"SortKeyPrefix","SS":null}}`

We can see that expression on only 3 attributes requires us to maintain large amount of text and the scope of error increases with this approach. `Ease of use` is reduced because of writing long expression which also reduces `Readability`. `Maintainability` becomes very hard when we have to modify our expression.

# AWS SDK expression package

1. When using [expression package](https://pkg.go.dev/github.com/aws/aws-sdk-go-v2/feature/dynamodb/expression#section-documentation) we have to maintain document path of each attribute so if we have 50+ attributes we will need 50+ document path variables one for each `leaf attributes`. Document path of the above model:

```go
package documentpaths

// DocumentPath of DDB items
var (
	PKDocumentPath            = "pk"
	SKDocumentPath            = "sk"
	NameDocumentPath          = "name"
	BankDetailsDocumentPath   = "bank_details"
	FamilyDetailsDocumentPath = "family_details"
	PhoneNosDocumentPath      = "phone_nos"

	BankDetailsAccountsDocumentPath    = "bank_details.accounts"   // since this is a list it's not usable as is, we have to append index
	FamilyDetailsChildrenDocumentPath  = "family_details.children" // since this is a list it's not usable as is, we have to append index
	FamilyDetailsIsMarriedDocumentPath = "family_details.is_married"

	BankDetailsAccountsBankAccountNumberDocumentPath = "bank_details.accounts[%s].bank_account_number"
	BankDetailsAccountsAccountTypeDocumentPath       = "bank_details.accounts[%s].account_type"

	FamilyDetailsChildrenNameDocumentPath = "family_details.children[%s].name"
	FamilyDetailsChildrenDOBDocumentPath  = "family_details.children[%s].dob"
)
```

2. We have to maintain expression package builder objects i.e. `ProjectionBuilder`, `KeyConditionBuilder`, `ConditionBuilder` & `UpdateBuilder`. All the expression will have to stored in these objects which will then finally be passed to the main expression builder i.e. expression.NewBuilder()

```go
    // maintaining individual builder objects which will be used to generate the final expression
    projectionBuilder := expression.ProjectionBuilder{}
	keyConditionBuilder := expression.KeyConditionBuilder{}
	conditionBuilder := expression.ConditionBuilder{}
	updateBuilder := expression.UpdateBuilder{}

    conditionBuilder = conditionBuilder.And(...) // create a new condition and assign back to existing variable which will be used to create the final expression
```

# Dynexpr

1. `Dynexpr will perform code generation which will generate models of DDB items tighlty copouled with `ProjectionBuilder`, `KeyConditionBuilder`, `ConditionBuilder`&`UpdateBuilder`.
2. It will handle document path construction for us, there is no need to maintain document path separately.

# Comparison: expression package & dynexpr

Lets generate expression of each type i.e. `ProjectionBuilder`, `KeyConditionBuilder`, `ConditionBuilder` & `UpdateBuilder` via both aws expression and dynexpr.

## Projection Expression Generation

### via aws expression package

```go
    // DocumentPath of DDB items
    var (
        PKDocumentPath            = "pk"
        ...
    )

    projectionBuilder = projectionBuilder.AddNames(
        expression.Name(documentpaths.PKDocumentPath),
        expression.Name(documentpaths.SKDocumentPath),
        expression.Name(documentpaths.NameDocumentPath),

        expression.Name(fmt.Sprintf(documentpaths.BankDetailsAccountsAccountTypeDocumentPath, "1")),
        expression.Name(fmt.Sprintf(documentpaths.BankDetailsAccountsBankAccountNumberDocumentPath, "1")),
        expression.Name(fmt.Sprintf(documentpaths.BankDetailsAccountsAccountTypeDocumentPath, "3")),
        expression.Name(fmt.Sprintf(documentpaths.BankDetailsAccountsBankAccountNumberDocumentPath, "3")),
        expression.Name(fmt.Sprintf(documentpaths.BankDetailsAccountsAccountTypeDocumentPath, "5")),
        expression.Name(fmt.Sprintf(documentpaths.BankDetailsAccountsBankAccountNumberDocumentPath, "5")),

        expression.Name(documentpaths.FamilyDetailsIsMarriedDocumentPath),
        expression.Name(fmt.Sprintf(documentpaths.FamilyDetailsChildrenDOBDocumentPath, "2")),
        expression.Name(fmt.Sprintf(documentpaths.FamilyDetailsChildrenNameDocumentPath, "2")),
        expression.Name(fmt.Sprintf(documentpaths.FamilyDetailsChildrenDOBDocumentPath, "10")),
        expression.Name(fmt.Sprintf(documentpaths.FamilyDetailsChildrenNameDocumentPath, "10")),
    )
```

### via dynexpr

```go
    rootExpBldr.PK.Project()
    rootExpBldr.SK.Project()
    rootExpBldr.Name.Project()

    bankdetailsAccounts := rootExpBldr.BankDetails.AR().Accounts
    bankdetailsAccounts.Index(1).AR().AccountType.Project()
    bankdetailsAccounts.Index(1).AR().BankAccountNumber.Project()
    bankdetailsAccounts.Index(3).AR().AccountType.Project()
    bankdetailsAccounts.Index(3).AR().BankAccountNumber.Project()
    bankdetailsAccounts.Index(5).AR().AccountType.Project()
    bankdetailsAccounts.Index(5).AR().BankAccountNumber.Project()

    familyDetails := rootExpBldr.FamilyDetails.AR()
    familyDetails.IsMarried.Project()
    familyDetails.Children.Index(2).AR().DOB.Project()
    familyDetails.Children.Index(2).AR().Name.Project()
    familyDetails.Children.Index(10).AR().DOB.Project()
    familyDetails.Children.Index(10).AR().Name.Project()
```

## Key/Condition Expression Generation

### via aws expression package

```go
    // DocumentPath of DDB items
    var (
        PKDocumentPath            = "pk"
        ...
    )

    keyConditionBuilder = keyConditionBuilder.And(
		expression.Key(documentpaths.PKDocumentPath).Equal(expression.Value("PartionValue")))
    keyConditionBuilder = keyConditionBuilder.And(
		expression.Key(documentpaths.SKDocumentPath).BeginsWith("SortKeyPrefix"))
    conditionBuilder = conditionBuilder.And(
		expression.Name(documentpaths.NameDocumentPath).BeginsWith("NamePrefix"))
    conditionBuilder = conditionBuilder.And(
		expression.Name(fmt.Sprintf(documentpaths.BankDetailsAccountsBankAccountNumberDocumentPath, "1")).AttributeExists())
    conditionBuilder = conditionBuilder.And(
		expression.Name(fmt.Sprintf(documentpaths.BankDetailsAccountsBankAccountNumberDocumentPath, "1")).
			Equal(expression.Value("SomeBankAccntNumber")))
    conditionBuilder = conditionBuilder.And(
		expression.Name(fmt.Sprintf(documentpaths.FamilyDetailsChildrenNameDocumentPath, "2")).
			Equal(expression.Value("ChildrenName")))

```

### via dynexpr

```go
    rootExpBldr.PK.AndWithCondition()(
		rootExpBldr.PK.GetKeyBuilder().Equal(expression.Value("PartionValue")))
    rootExpBldr.SK.AndWithCondition()(
		rootExpBldr.SK.GetKeyBuilder().BeginsWith("SortKeyPrefix"))
    rootExpBldr.Name.AndWithCondition()(
		rootExpBldr.Name.GetNameBuilder().BeginsWith("NamePrefix"))

    bankAccount1AccntNumber := bankdetailsAccounts.Index(1).AR().BankAccountNumber
    bankAccount1AccntNumber.
		AndWithCondition()(expression.ConditionBuilder(
                    bankAccount1AccntNumber.GetNameBuilder().AttributeExists()))
    bankAccount1AccntNumber.
		AndWithCondition()(expression.ConditionBuilder(
                    bankAccount1AccntNumber.GetNameBuilder().Equal(expression.Value("SomeBankAccntNumber"))))
    familyDetailsChil2Name := familyDetails.Children.Index(2).AR().Name
    familyDetailsChil2Name.
		AndWithCondition()(expression.ConditionBuilder(familyDetailsChil2Name.GetNameBuilder().
                    Equal(expression.Value("ChildrenName"))))

```

## Update Expression Generation

### via aws expression package

```go
    // DocumentPath of DDB items
    var (
        PKDocumentPath            = "pk"
        ...
    )

    updateBuilder = updateBuilder.Add(expression.Name(documentpaths.NameDocumentPath), expression.Value("New Name"))
    updateBuilder = updateBuilder.Set(expression.Name(fmt.Sprintf(documentpaths.BankDetailsAccountsBankAccountNumberDocumentPath, "1")),
		expression.Value("NewBankAccntNumber"))
    updateBuilder = updateBuilder.Set(expression.Name(fmt.Sprintf(documentpaths.BankDetailsAccountsBankAccountNumberDocumentPath, "1")),
		expression.Value(CURRENT))
```

### via dynexpr

```go
    rootExpBldr.Name.AddValue(dynexpr.UPDATE_SET, "New Name")
    bankdetailsAccounts.AR().BankAccountNumber.AddValue(dynexpr.UPDATE_SET, "NewBankAccntNumber")
    bankdetailsAccounts.AR().AccountType.AddValue(dynexpr.UPDATE_SET, CURRENT)
```

# Which to use?

It depends on usecase:

1.  If you DDB schema is heavy(greater than 25 attributes) then [dynexpr](https://github.com/gauxs/dynexpr) is more apt else [expression package](https://pkg.go.dev/github.com/aws/aws-sdk-go-v2/feature/dynamodb/expression#section-documentation) will be sufficient
2.  If you dont want to maintain document path then [dynexpr](https://github.com/gauxs/dynexpr) is more apt else [expression package](https://pkg.go.dev/github.com/aws/aws-sdk-go-v2/feature/dynamodb/expression#section-documentation) is more apt
