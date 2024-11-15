## **Requirement Document**

### **1. Project Overview**
The JSON Manipulation DSL (Domain-Specific Language) is a user-friendly tool designed for non-engineers to perform complex operations on JSON data. It combines the familiarity of Excel-like formulas with intuitive syntax, enabling users to manipulate, analyze, and extract meaningful insights from JSON. The DSL will provide capabilities like arithmetic operations, conditional logic, and string concatenation, along with features for summarization, filtering, and context generation.

---

### **2. Objectives**
- Simplify JSON manipulation for non-technical users.
- Provide an Excel-like experience with well-known functions (`SUM`, `COUNTIF`, `IF`, `CONCATENATE`, etc.).
- Ensure ease of use through guided workflows, templates, and visual aids.
- Support integration with downstream applications like OpenAI APIs by generating context from JSON.

---

### **3. Functional Requirements**

#### **3.1. Core Features**
1. **Excel-Like Functions**:
   - **Basic Math**: `SUM`, `AVERAGE`, `MIN`, `MAX`.
   - **Conditional Logic**: `IF(condition, true_value, false_value)`, `COUNTIF(condition)`.
   - **String Manipulation**: `CONCATENATE`, `LEN`, `UPPER`, `LOWER`.
   - **Aggregation**: `GROUPBY`, `REDUCE`.

2. **JSON Field Access**:
   - Support dot (`.`) notation for nested fields.
   - Enable array indexing: `orders[0].price`.
   - Example: `SUM(orders.price * orders.quantity)`.

3. **Iterative Operations**:
   - **Mapping**: Transform elements in an array.
     - Example: `MAP(orders, order -> order.item + ": $" + order.price)`.
   - **Filtering**: Extract subsets of data.
     - Example: `FILTER(orders, order -> order.price > 100)`.
   - **Reduction**: Aggregate results from arrays.
     - Example: `REDUCE(orders, total -> total + order.price)`.

4. **Context Generation**:
   - Allow users to define the output structure (`context`).
   - Example:
     ```dsl
     context is {
         "Total Revenue": SUM(orders.price * orders.quantity),
         "High-Value Orders": COUNTIF(orders.price > 100)
     }
     ```

---

#### **3.2. Ease of Use**
1. **Natural Language-Like Syntax**:
   - Minimize technical jargon; use readable, plain-text expressions.

2. **Interactive Editor**:
   - Formula bar for writing DSL scripts.
   - Auto-suggestions for functions, fields, and syntax.

3. **Visual JSON Explorer**:
   - Show JSON structure as a tree view or table.
   - Allow users to select fields directly.

4. **Templates for Common Tasks**:
   - Provide prebuilt scripts for common use cases:
     - Summing order totals.
     - Filtering high-value transactions.
     - Generating user reports.

---

#### **3.3. Real-Time Feedback**
1. **Syntax Validation**:
   - Highlight errors in real-time.
   - Example: "Field `order.price` not found in JSON."

2. **Intermediate Results**:
   - Show outputs at each step for transparency.

3. **Error Messages**:
   - Provide clear, user-friendly messages.
   - Example: "SUM requires a numeric array but found a string."

---

#### **3.4. Integration**
1. **Export Results**:
   - Output context as JSON or CSV for downstream use.
   - Example: "Send summarized context to OpenAI API."

2. **Web Interface**:
   - Accessible via a browser-based application with interactive UI.
   - REST API for programmatic access.

---

### **4. Non-Functional Requirements**
1. **Performance**:
   - Handle JSON files up to 10MB efficiently.
   - Process large arrays with lazy evaluation.

2. **Security**:
   - Validate user inputs to prevent malicious use.
   - Avoid arbitrary code execution.

3. **Scalability**:
   - Allow concurrent users to work with independent JSON data.

4. **Compatibility**:
   - Support integration with APIs, such as OpenAI for context generation.

5. **Localization**:
   - Provide multi-language support for global users.

---

### **5. User Interface Requirements**

#### **5.1. Key Components**
1. **Editor Panel**:
   - Formula bar for writing DSL expressions.
   - Inline syntax hints and function suggestions.

2. **JSON Viewer**:
   - Interactive JSON structure viewer.
   - Allow field selection for DSL scripts.

3. **Output Panel**:
   - Real-time preview of results.
   - Show context as a collapsible JSON or table.

4. **Templates & Wizards**:
   - Guided steps for creating common scripts.
   - Example: “Calculate Total Revenue” wizard.

---

### **6. Example User Stories**

#### **6.1. User Story 1: Summing Order Totals**
**As a** non-technical user,  
**I want** to calculate the total revenue from all orders,  
**So that** I can generate a sales summary.

**DSL Script**:
```dsl
let totalRevenue = SUM(orders.price * orders.quantity)
context is { "Total Revenue": totalRevenue }
```

#### **6.2. User Story 2: Generating User Reports**
**As a** manager,  
**I want** to create a report summarizing user spending,  
**So that** I can identify high-value customers.

**DSL Script**:
```dsl
let userSummaries = MAP(users, user -> user.name + " spent $" + SUM(user.orders.price))
context is { "User Summaries": JOIN(userSummaries, "; ") }
```

---

### **7. Technology Stack**
- **Frontend**:
  - React.js or Vue.js for UI.
  - JSON viewer libraries (e.g., `react-json-view`).

- **Backend**:
  - Node.js or Python for DSL interpretation and execution.
  - REST API for DSL execution.

- **Database**:
  - PostgreSQL or MongoDB for storing DSL scripts and results.

---

### **8. Project Milestones**
1. **Week 1-2**: Requirements finalization and prototype design.
2. **Week 3-5**: Develop core DSL interpreter.
3. **Week 6-8**: Build interactive editor and visual JSON explorer.
4. **Week 9-10**: Integrate templates and real-time feedback.
5. **Week 11-12**: Test, deploy, and onboard users.

---

### **9. Risks & Mitigation**
| **Risk**                          | **Mitigation**                                   |
|-----------------------------------|-------------------------------------------------|
| Users may find syntax confusing.  | Provide training, tooltips, and detailed guides.|
| Performance issues with large JSON| Use lazy evaluation and efficient data parsing. |
| Misuse of functions for malicious intent | Validate DSL scripts and limit operations.  |

---

### **10. Success Criteria**
1. Users can manipulate JSON with minimal training.
2. The DSL integrates seamlessly with OpenAI API workflows.
3. Non-engineers can independently generate accurate outputs.
