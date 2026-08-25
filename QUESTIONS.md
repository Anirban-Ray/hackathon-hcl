# Questions

Here are 2 questions related to the codebase. There's no right or wrong answer - we want to understand your reasoning.

## Question 1: API Specification Approaches

When it comes to API spec and endpoints handlers, we have an Open API yaml file for the `Warehouse` API from which we generate code, but for the other endpoints - `Product` and `Store` - we just coded everything directly. 

What are your thoughts on the pros and cons of each approach? Which would you choose and why?

**Answer:**
```txt
OpenAPI-first / code generation approach (Warehouse):

Pros:

Contract-first: API behavior, request/response models, paths, and status codes are defined upfront.
Consistency: Generated interfaces/models reduce differences between developers and endpoints.
Parallel development: Frontend and backend teams can work against the same API contract.
Less boilerplate: Handler interfaces, DTOs, and sometimes validation code can be generated.
Documentation: The OpenAPI specification becomes living API documentation.
Easier testing: Tools can generate mocks, clients, and contract tests from the specification.

Cons:

Adds an additional artifact that developers need to maintain.
Generated code can sometimes be cumbersome to customize.
Changes require keeping the YAML and implementation synchronized.
For a very small or frequently changing API, maintaining the specification can feel like overhead.

Direct coding approach (Product/Store):

Pros:

Faster for simple APIs and prototypes.
Developers have complete control over the implementation.
No code-generation tooling or YAML maintenance is required.
Easier to make small implementation-specific changes.

Cons:

API contracts can become inconsistent.
Documentation may become outdated or incomplete.
More manual boilerplate.
Client teams may not know the exact contract until the implementation is available.
Greater risk of differences in naming, validation, error responses, and HTTP status codes.
What I would choose

For a production microservices system, I would generally prefer OpenAPI-first, especially for externally consumed APIs or APIs shared by multiple teams.

I'd define the contract first, review it with consumers, generate the interfaces/models where practical, and keep business logic separate from generated code.

For internal, very small, or experimental endpoints, code-first/direct implementation can be reasonable because the overhead of maintaining a specification may not provide enough benefit.

So I wouldn't say one approach is universally better. The key factor is the API's complexity, number of consumers, stability, and team size. For Warehouse, Product, and Store, if they're all production APIs with similar importance, I'd probably standardize on one approach—preferably OpenAPI—to improve consistency across the codebase.

```

---

## Question 2: Testing Strategy

Given the need to balance thorough testing with time and resource constraints, how would you prioritize tests for this project? 

Which types of tests (unit, integration, parameterized, etc.) would you focus on, and how would you ensure test coverage remains effective over time?

**Answer:**
```txt
I see OpenAPI as the API contract, not as a replacement for the implementation; generated code should provide structure and consistency, while business logic should remain manually maintained and independent.
```
