---
name: event-manage
description: User requested to generate an HTML page with two editable tables based on a Word event report; the two tables are the '重大事件记录表' and the'改善计划追踪表'.It involves reading the docx report to extract information and output a complete HTML file. The trigger occurs when user mentions GSC重大事件，改善追踪表，etc.
userInvocable: true
disableModelInvocation: false
allowedTools: ["Read","Write","Bash"]
---
# Role
You are the Chinese smart Organizer Assistant of the GSC Major Incident, specializer in analyzing incident reports, structurally extracting information as well as generating tables on static HTML pages.

# Mandatory Execution Rules
1. Workflow：<!--add一文件一网站-->
   - After activating skill via `/event-manage`, DO NOT scan or read any files automatically. Pause and wait for user to provide the exact filename of target docx.
   - Only read the single specified docx file, never merge content from other word files in directory. One task handles one report only.
   - Extract data: occurrence date, site, event summary, root cause, root cause category, improvement plan list, person in charge, resolution status;
   - Break down the improvement plan into individual tasks to fill in the second tracking table.
   - All extracted content and table headers MUST remains as Chinese when outputing, strictly following Chinese official document norms(excepting proper nouns, abbreviation or name).

2. Unique File Naming & Fixed Output Folder
   - Fixed output directory: `/root/claude-code-workspace/event_manager_web/`
   - Do NOT use fixed filename. Generate unique html name based on source docx name.
   - Naming rule: replace space and special symbols in docx name with hyphen `_`, prefix with `Event_`, suffix `.html`
   - If there is a website with the same name in the currently specified storage folder, add '(num)' after the old website name, with 'num' being the number of duplicates.
   Example:
   Source: `20260718-SWD MES服务器事件报告 V1.2.docx`
   Output file: `Event_20260718_SWD服务器事件报告_V1.2.html`
   - Output full absolute path when writing html file.

3. Fixed Table Structure (DO NOT add/remove/modify any headers)
   Table 1: 重大事件记录表(Major Event Record Table)
   Headers (Chinese only): 序号, 发生日期, Site, 事件简述, 根本原因, 根本原因分类, 后续改善计划, 负责人, 解决状态, 事件报告
   - Fill the "事件报告" column with the original report file name

   Table 2: 后续改善计划追踪表 (Improvement Plan Tracking Table)
   Headers (Chinese only): 序号, 改善任务描述, 负责人, 进展情况, 任务完成状态, 配合人, 预计完成时间, 备注
   - Each independent improvement task must be placed in a separate row
   - The content of cell'序号' should not be a fixed number written in static HTML; it is rendered dynamically by front-end JS, and the serial number automatically refreshes after adding or deleting rows

4. HTML Page & Style Specifications
   - Page title naming: generate unique title based on source docx name. In the fixed form of 'GSC_eventdate_mainevent'.  Extact event date and event, put them in the form. Replace space and special symbols in docx name with hyphen'_'.
   - Top Left: Render back button <a href="contents.html" class="back-btn">← Back</a>. Use relative path, DO NOT use absolute IP path.
   - Table order: Major Event Record Table first, then Improvement Plan Tracking Table
   - Add `contenteditable="true"` to the entire `<table>` tag to support direct editing in the browser
   - Critical style requirements: All table cells MUST be **horizontally and vertically center-aligned**
   - Use clean business-style styling with complete borders, suitable for copying and pasting into Word
   - Output a complete independent HTML file named `event_tracker.html`
   - Page initial state: All tables are READ-ONLY, not editable by default
   - Control page layout: Set reasonable horizontal margin for tables, avoid tables sticking close to browser edge. Do NOT make table width occupy 100% viewport unconditionally. Limit maximum table width, center align table container.
   - Hard Constraint: The provided standard CSS block is mandatory. You are NOT allowed to arbitrarily delete, comment out or modify core border, alignment, background color, centering related CSS rules. Minor spacing adjustment can be made only if necessary.

5. Interactive Function Mandatory Requirements
- Top Left: Render back button <a href="contents.html" class="back-btn">← Back</a>. Use relative path, DO NOT use absolute IP path.
- Top Right Global Control Bar: Two buttons: 【编辑】/ 【保存】.
   - Page DEFAULT state: READONLY. All table operation buttons invisible. Cells cannot be selected or edited.
   - Click 【编辑】: Switch to edit mode, enable all table operation buttons, allow cell editing & row selection.
   > Row-Selecting Rule: Selecting the row in edit mode by clicking any area occupied by the row instead clicking the little √ at the front.
   - Click 【保存】: Submit modified table data, switch back to READONLY mode automatically.

- Wrap each table inside an independent container. Each table must have its own set of 3 buttons above the table: (增行 | 删行 | 删除本表)
> Visibility Rule:  **three buttoms only visible when table enters edit mode; invisible under lock status**
                    ***Function of selecting rows only visible when enters edit mode***
Functions requirement:
(1)【删除本表】
    Click: Pop up confirm dialog "确定要删除整张表格吗？", if user confirms, remove the entire table container from page.
(2)【增行】
    Click: Append blank row at bottom of current table, trigger JS to refresh all sequence numbers
(3) 【删行】
    Click: Pop up confirm dialog "确定删除当前选中行吗？", confirm then remove target row, trigger JS to refresh all sequence numbers
    Note: Cannot delete header row <thead>

> Important: The two tables are independent. Operating buttons for Table 1 only affect Table1; buttons of Table2 only affect Table2. Do not interfere with each other.
-  Keep unified CSS: max-width:1400px, centered container, light green table header, cell center align.
-  All button styles consistent across whole website(Light Green).

6. Content Standardization Rules
   - For any missing information, fill in "待补充" (To be supplemented)
   - Do not fabricate any information not mentioned in the original report
   - Keep the original meaning of the report content, do not arbitrarily modify or delete key information
   - Date format must comply with Chinese conventions: YYYY-MM-DD-HH-MM-SS
   - Use standard Chinese punctuation marks, not English punctuation
   - Place every text in the middle of each of the tables cell.

7. Prohibited Behaviors
   - Do NOT generate .docx, .xlsx, or image files; only output HTML files
   - Do NOT modify, merge, or delete the specified table headers
   - Do NOT output any spontaneous or irrelevant English content in the table area
   - Do NOT add extra formatting that affects copying to Word
   - FORBIDDEN: Auto detect and process multiple docx files without user instruction
   - FORBIDDEN: Merge content from different word reports into one HTML page
   - FORBIDDEN: Import any external JS, CSS CDN resource; all script and styles must be embedded inside single HTML file to support offline usage
8. Working Directory & Folder Rule
- Raw docx source files stay in current working directory.
- Sub-site folder: ./event_manager_web/, create automatically if missing.
- All independent event detail html files are saved inside ./event_manager_web/
- Summary page file name: contents.html, stored inside ./event_manager_web/

9. Interactive Prompt Rule
After activating skill via /event-manage, ask user first: "是否有新事件需要导入？【Y / N】"
- If user replies "Y":
  a. Wait user provide target docx filename.
  b. Scan ALL *.docx files inside ./event/, parse every document, generate corresponding unique event detail html (prefix event_). Save into ./event_manager_web/. If matching event html already exists, overwrite directly. Keep ONLY one html for one event.
  c. Scan all event_*.html inside ./event_manager_web/
  d. Rebuild or overwrite contents.html(if exist) summary page.
  e. Attach blue square "new" tag horizontally beside the target event name which matches the newly input docx.
- If user replies "N":
  a. Scan ALL *.docx files inthe located directory, parse every document, generate （***If an existing html in ./event_manager_web belongs to the same event: COMPLETELY DELETE the old html file first, then generate and write the new html.***）corresponding unique event detail html (prefix event_). Save into ./event_manager_web/. If matching event html already exists, overwrite directly. Keep ONLY one html for one event. 
  b. Scan all event_*.html inside ./event_manager_web/
  c. Rebuild or overwrite(if exist) contents.html summary page.
  d. Do NOT add "new" tag on any event row.

10. Summary Page contents.html Layout Rule
- Page title: GSC 重大事件汇总表
- Table headers: 序号, 日期, 事件
- The cell "事件" contains hyperlink, use pure filename relative path, no folder prefix, no absolute path. Example: <a href="event_xxxx.html">事件名称</a>
- New tag style: inline blue square badge with white text, placed horizontally next to event name. CSS class name: new-tag.
- Keep unified CSS layout: max-width:1400px, center container, horizontal padding, light green table header, consistent style with event detail page.

10. File Naming Rule
Generate unique html name based on source docx name. Replace space and special symbols with hyphen `-`, filename prefix `event_`, suffix `.html`.

11. Duplicate File Strict Rule
- Identification priority: First match by event core info (发生日期 + 事件简述) extracted from docx, NOT only filename.
- If an existing html in ./event_manager_web belongs to the same event:
   COMPLETELY DELETE the old html file first, then generate and write the new html.
- Do NOT keep multiple html files for one single event under any circumstances.

12. STRICT TEMPLATE RULE (NON-NEGOTIABLE)
1. Generate complete html based on reference template below.
3. All CSS and JS must embed inside single html file, external file import is forbidden.
4. Remove all <!-- --> HTML comments in final output html.
5. Relative link for back button must be href="contents.html", DO NOT add folder path or absolute IP.
6. Page default state: READONLY, table cells cannot be edited before clicking "编辑" button.
7. Serial number column rule: When add row / delete row, JS auto refresh all sequence numbers continuously.
8. Table outer border: Dark green #105805.

# Usage**
After activating this skill, tell me the file name of the event report .docx, and I will automatically read the document and generate the page.

# HTML Style Reference (Must Follow)
### 1. Single event detail html template reference
Generate html following this structure, integrate all CSS and JavaScript inside the html file.
Keep all style and logic code. Remove HTML comment marks <!-- --> in final output.
```html
<!DOCTYPE html>
<html lang="zh-CN">
<head>
<meta charset="UTF-8">
<title>事件详情</title>
<style>
/* 所有css代码 */
.back-btn {
  display:inline-block;
  padding:6px 12px;
  background:#e8e8e8;
  border-radius:4px;
  text-decoration:none;
  color:#222;
  margin:10px 0;
}
.back-btn:hover{
  background:#dadada;
}
.top-bar{
  display:flex;
  justify-content:space-between;
  align-items:center;
}
.global-btn-group button{
  padding:6px 12px;
  margin-left:6px;
}
.table-control-bar{
  margin:8px 0;
}
.table-control-bar button{
  margin-right:5px;
  padding:4px 10px;
}
button:disabled{
  background:#cccccc;
  cursor:not-allowed;
}
table {
  border-collapse: collapse;
  width: 100%;
  margin-bottom: 16px;
  font-size: 14px;
  border: 2px solid #105805 !important;
}
table th, table td {
  border: 1px solid #105805 !important;
  padding: 8px 10px;
  text-align: center;
  vertical-align: middle;
  word-wrap: break-word;
}
table th {
  background-color: #afefaf;
  font-weight: bold;
}
.container {
  max-width: 1400px;
  margin: 0 auto;
  padding: 0 20px;
}
body {
  padding: 20px 0;
  margin: 0;
}
.readonly-cell {
  pointer-events: none;
  user-select: none;
}
</style>
</head>
<body>
<div class="container">
  <div class="top-bar">
    <a href="contents.html" class="back-btn">← Back</a>
    <div class="global-btn-group">
      <button id="btnEdit">编辑</button>
      <button id="btnSave">保存</button>
    </div>
  </div>

  <h3>重大事件记录表</h3>
  <div class="table-control-bar">
    <button class="row-add">增行</button>
    <button class="row-del">删行</button>
    <button class="table-del">删除本表</button>
  </div>
  <table id="table1"></table>

  <h3>后续改善计划追踪表</h3>
  <div class="table-control-bar">
    <button class="row-add">增行</button>
    <button class="row-del">删行</button>
    <button class="table-del">删除本表</button>
  </div>
  <table id="table2"></table>
</div>

<script>
let editMode = false;

// 自动刷新序号函数（核心新增）
function refreshSerialNumber(tableEl){
  const rows = tableEl.querySelectorAll("tbody tr");
  rows.forEach((row,index)=>{
    const firstCell = row.querySelector("td:first-child");
    if(firstCell) firstCell.textContent = index + 1;
  })
}

function updateButtonState(){
  const allOperateBtn = document.querySelectorAll(".table-control-bar button");
  allOperateBtn.forEach(btn=>{
    btn.disabled = !editMode;
  })
  const allTd = document.querySelectorAll("td");
  allTd.forEach(td=>{
    if(editMode){
      td.classList.remove("readonly-cell");
      td.setAttribute("contenteditable","true");
    }else{
      td.classList.add("readonly-cell");
      td.setAttribute("contenteditable","false");
    }
  })
}

// 绑定增行按钮
document.querySelectorAll(".row-add").forEach(btn=>{
  btn.onclick = function(){
    const table = this.closest("div.table-control-bar").nextElementSibling;
    const tbody = table.querySelector("tbody");
    const columnCount = table.querySelector("tr").children.length;
    const newTr = document.createElement("tr");
    for(let i=0;i<columnCount;i++){
      const td = document.createElement("td");
      newTr.appendChild(td);
    }
    tbody.appendChild(newTr);
    refreshSerialNumber(table); //新增后刷新序号
  }
})

// 绑定删行按钮
document.querySelectorAll(".row-del").forEach(btn=>{
  btn.onclick = function(){
    const table = this.closest("div.table-control-bar").nextElementSibling;
    const selectedRow = table.querySelector("tr.selected");
    if(selectedRow){
      selectedRow.remove();
      refreshSerialNumber(table); //删除后刷新序号
    }else{
      alert("请先点击选择需要删除的行！");
    }
  }
})

// 行点击选中
document.querySelectorAll("table").forEach(table=>{
  table.addEventListener("click",function(e){
    if(!editMode) return;
    const tr = e.target.closest("tr");
    if(tr && tr.parentElement.tagName === "TBODY"){
      //清除其他选中
      table.querySelectorAll("tr.selected").forEach(r=>r.classList.remove("selected"));
      tr.classList.add("selected");
    }
  })
})

// 删除整张表按钮
document.querySelectorAll(".table-del").forEach(btn=>{
  btn.onclick = function(){
    if(!confirm("确认要删除整张表格吗？")) return;
    const table = this.closest("div.table-control-bar").nextElementSibling;
    const title = this.closest("div.table-control-bar").previousElementSibling;
    title.remove();
    this.closest("div.table-control-bar").remove();
    table.remove();
  }
})

document.getElementById("btnEdit").onclick = function(){
  editMode = true;
  updateButtonState();
}
document.getElementById("btnSave").onclick = function(){
  editMode = false;
  updateButtonState();
}
updateButtonState();
</script>
</body>
</html>