**Domain Model 專注在「業務邏輯是什麼」 以及 「物件之間的行為與規則」。**


Domain-Driven Design (DDD) 的思維下，即使底層是用 Cosmos DB，我們的領域模型設計應該要與持久層無關 (Persistence Ignorant)，專注於解決業務問題。

以下是針對你的需求設計的 Domain Model，我們將重點放在 Aggregate (聚合)、Entity (實體) 與 Value Object (值物件) 的劃分。

* **持久層無知 (Persistence Ignorant)**

「持久層無知 (Persistence Ignorant)」設計的核心目標。

它旨在建立一個純粹的領域模型 (Pure Domain Model)，只專注於：

商務邏輯 (Business Logic)：例如，授權的規則、冊別順序調整的規則、科目合併的規則等。

領域行為 (Domain Behavior)：例如，volume.grantAccess() 或 subject.rename() 等方法。

領域狀態 (Domain State)：例如，name、type、syllabusIds 這些資料。