**项目概述：**

基于FastAPI/LangChain/MySQL/Chroma/Vue，结合RAG与MCP工具调用的课程智能助手;
实现账号注册/登录以及JWT鉴权；
管理员可进行课表、课程、资料、学生信息管理；
学生可通过课程助手查询本人课表、询问课程资料、生成并保存学习计划；
页面实时展示工具调用过程和流式回答。


**技术栈：**

FastAPI、LangChain、RAG、Embedding、Chroma、MCP、MySQL、Vue 3、SSE。


**AI相关逻辑：**
- 基于 FastMCP 搭建独立工具服务，提供课表查询、资料检索、计划保存三个工具，由 Agent 按问题选择调用；用户身份由工具从服务端验证过的登录凭据取得，工具参数没有用户编号时，模型无法指定查询或写入他人数据。

- 实现课程资料 RAG 入库链路：提取 TXT、MD、PDF、DOCX 文本，递归分块后经 Embedding 写入向量库；片段按文档 ID 编号，重新入库和删除资料时先清理旧片段，避免新旧内容同时被检索。

- 检索返回 Top 片段及来源文件名，工具区分检索服务失败与没有结果，提示词约束片段不含所问内容时说明未找到依据，避免用相近片段编造或凭空编造。

- 保存计划使用服务端生成的轮次标识与数据库唯一约束，防止模型在同一轮对话中重复写入；SSE 将工具过程、增量回答与最终结果分事件推送到 Vue 页面。

- 实现资料原文件、数据库记录与向量片段的生命周期管理，失败时执行补偿与状态核对，确认数据库删除结果后再清理原文件。


**后端相关逻辑：**

- 整体代码结构按 API、Schema、Service 和 Model 分层实现业务，区分参数格式校验、业务存在性校验、当前用户鉴权与角色权限。

- 为学生查询和计划操作绑定当前用户，页面课表接口覆盖学生自行传入的用户筛选条件，MCP 工具从 JWT 取得用户身份。

- 复用课表查询与计划保存服务，页面使用分页结果，工具使用适合当前数据量的完整列表；不同入口独立管理会话和返回结构。


**业务主体：**

<img width="653" height="470" alt="业务" src="https://github.com/user-attachments/assets/cb49b245-f0ad-4ac8-9b1b-8bc3b8c9219f" />


**对话时序流：**

<img width="1529" height="871" alt="时序流" src="https://github.com/user-attachments/assets/76aacd0e-17f9-4fd8-b2dc-7d69b1e68904" />




**管理员界面：**
<img width="2539" height="790" alt="管理员1" src="https://github.com/user-attachments/assets/3ad7379a-db1f-429a-8e37-46c614016473" />
<img width="2524" height="586" alt="管理员1-1" src="https://github.com/user-attachments/assets/fb0ac7b5-ca6c-4ef4-a830-528ce9be4325" />
<img width="2249" height="367" alt="管理员1-2" src="https://github.com/user-attachments/assets/f17869c9-fa13-4df7-9f05-0041c21b6884" />
<img width="2530" height="430" alt="管理员2" src="https://github.com/user-attachments/assets/bfccfc26-740d-42fd-80e8-507b3a634cb6" />
<img width="2536" height="454" alt="管理员3" src="https://github.com/user-attachments/assets/1c6c2ec9-679d-4623-96e2-219421cb0efb" />
<img width="2534" height="733" alt="管理员4" src="https://github.com/user-attachments/assets/8d73b8a5-9c56-4e62-8ce5-7c0d8e356762" />
<img width="2533" height="624" alt="管理员5" src="https://github.com/user-attachments/assets/66574631-4d8b-4443-9bf3-439e7aca5626" />


**学生界面：**
<img width="2502" height="646" alt="学生1" src="https://github.com/user-attachments/assets/1a03d8fc-5af4-46b1-a8e6-a495d27f90ff" />
<img width="2272" height="643" alt="学生2" src="https://github.com/user-attachments/assets/01976d38-0aa6-4421-9cfd-64216930a32b" />
<img width="2257" height="630" alt="学生3" src="https://github.com/user-attachments/assets/82d736b8-02c6-4454-b6e0-ae816c717e70" />
<img width="2516" height="1031" alt="学生4" src="https://github.com/user-attachments/assets/2d81fe51-f744-4ea0-b01d-7c370f5a063d" />
