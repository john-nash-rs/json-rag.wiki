### **1. General Layout**
The UI should be divided into the following sections:

1. **Top Navigation Bar**:
   - Contains the title of the tool.
   - Menu options: File (Upload JSON, Save), Help (Documentation, Tutorials), and Settings (Preferences, Language).

2. **Main Workspace**:
   - Split into three primary panels:
     - **JSON Viewer (Left Panel)**: Displays the JSON structure.
     - **DSL Editor (Center Panel)**: Interactive area to write or generate DSL scripts.
     - **Output Viewer (Right Panel)**: Shows the real-time results of the executed DSL.

3. **Footer**:
   - Displays hints, real-time validation messages, and progress indicators.

---

### **2. Key Components**

#### **2.1. JSON Viewer (Left Panel)**
- **Purpose**: Visualize and navigate the JSON structure.
- **Design**:
  - A collapsible tree view for JSON data.
  - Fields can be clicked to automatically insert their path into the DSL editor.
  - Search bar to quickly locate fields within the JSON.
- **Interactive Features**:
  - Hover over fields to see sample values.
  - Toggle between tree view and table view for arrays.

#### **2.2. DSL Editor (Center Panel)**
- **Purpose**: Write, edit, and debug DSL scripts.
- **Design**:
  - Resembles a spreadsheet formula bar with a larger editing area.
  - Syntax highlighting for functions, variables, and JSON fields.
  - Auto-complete suggestions for functions, JSON fields, and templates.
  - Tabs for managing multiple DSL scripts simultaneously.
- **Interactive Features**:
  - Templates for common tasks (e.g., Summing fields, Filtering data).
  - Drag-and-drop fields or functions into the editor.
  - Context-aware help: Hover over a function to see usage examples.

#### **2.3. Output Viewer (Right Panel)**
- **Purpose**: Display the results of the executed DSL script.
- **Design**:
  - Split view for JSON or table output.
  - Supports switching between text (raw JSON), tabular (Excel-like table), or visual (charts/graphs) formats.
  - Real-time updates as the script is modified.
- **Interactive Features**:
  - Expand/collapse sections of the output JSON.
  - Download options (JSON, CSV, Excel).
  - Validation highlights for incomplete or erroneous results.

#### **2.4. Guided Workflow**
- **Purpose**: Help users construct DSL scripts with step-by-step guidance.
- **Design**:
  - A modal or side panel opens with a wizard-like interface.
  - Prompts users to answer questions like:
    1. "What do you want to calculate? (Sum, Average, etc.)"
    2. "Which fields should be included?"
    3. "Do you want to filter the data?"
  - Generates DSL code dynamically based on user inputs.

---

### **3. Visual Design**
#### **3.1. Color Scheme**
- Use a clean, professional color palette:
  - Background: Light gray or white for high readability.
  - Panels: Subtle contrast (light blue or beige) to distinguish sections.
  - Syntax Highlighting: Colors for functions, fields, and keywords.
    - Functions: Blue
    - Strings: Green
    - Numbers: Orange

#### **3.2. Fonts and Icons**
- Use a modern sans-serif font like Roboto or Open Sans.
- Intuitive icons for actions like "Run," "Download," and "Help."

#### **3.3. Spacing**
- Maintain ample spacing between elements for a clutter-free experience.
- Use collapsible sections to optimize space usage.

---

### **4. User Interaction**

#### **4.1. Drag-and-Drop**
- Allow dragging JSON fields from the JSON viewer into the DSL editor.
- Drag templates into the editor for quick script creation.

#### **4.2. Real-Time Feedback**
- Display error messages and warnings in the editor as the user types.
- Highlight problematic lines or expressions.

#### **4.3. Live Previews**
- Show the output instantly in the output viewer as the DSL script is modified.

#### **4.4. Tooltips**
- Provide context-sensitive tooltips for functions, fields, and buttons.

#### **4.5. Undo/Redo**
- Include undo/redo functionality to let users experiment freely.

---

### **5. Mockup Example**

#### **Layout**

```
---------------------------------------------
| Top Navigation Bar                        |
|-------------------------------------------|
| JSON Viewer  |        DSL Editor         | Output Viewer  |
| (Tree View)  | (Editable Code Area)      | (Result Panel) |
|              |                           |               |
|              |                           |               |
---------------------------------------------
| Footer (Hints, Errors, Progress)          |
---------------------------------------------
```

#### **Example Workflow**
1. User uploads a JSON file via the **File menu**.
2. The **JSON Viewer** populates with a tree view of the JSON structure.
3. User clicks on a field (e.g., `orders.price`) in the JSON viewer, and its path (`orders.price`) is added to the **DSL Editor**.
4. User selects a template like "Calculate Total" from the template list.
5. The script (`SUM(orders.price)`) is generated in the DSL editor.
6. The output (`{"total": 1000}`) appears instantly in the **Output Viewer**.

---

### **6. Advanced Features**

#### **6.1. Mobile Compatibility**
- Simplify the UI for mobile with collapsible panels and touch-friendly controls.

#### **6.2. Dark Mode**
- Provide a dark mode for users working in low-light conditions.

#### **6.3. Multi-User Collaboration**
- Enable users to share and collaborate on scripts in real-time.
