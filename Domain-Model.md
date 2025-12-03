「業務邏輯是什麼」 以及 「物件之間的行為與規則」。


Domain-Driven Design (DDD) 的思維下，即使底層是用 Cosmos DB，我們的領域模型設計應該要與持久層無關 (Persistence Ignorant)，專注於解決業務問題。

以下是針對你的需求設計的 Domain Model，我們將重點放在 Aggregate (聚合)、Entity (實體) 與 Value Object (值物件) 的劃分。