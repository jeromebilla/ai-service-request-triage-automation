\# ServiceFlow AI

\## AI-Powered Service Request Triage \& Automation Platform



\*\*An independently developed AI portfolio project demonstrating how generative AI can support service operations, improve initial request assessment and assist staff with operational decision-making.\*\*



\*\*Project status:\*\* Functional demonstration MVP | \*\*AI integration:\*\* Google Gemini API



\---



\## 1. Project Overview



ServiceFlow AI is an AI-assisted service request triage platform designed to demonstrate how generative AI can help organisations manage incoming service requests more efficiently.



The project explores how AI can assist service teams by analysing incoming requests, identifying potential risks, recommending priorities and responsible departments, identifying missing information and preparing suggested responses for staff review.



The solution incorporates human oversight, review and approval workflows, audit activity and responsible AI considerations.



It was independently conceived and developed as a practical demonstration of applied AI, business process improvement and full-stack application development.



\## 2. Business Problem



Organisations managing high volumes of service requests can face several operational challenges:



\- Inconsistent categorisation and prioritisation of incoming requests.

\- Delays in identifying urgent or potentially safety-related issues.

\- Incomplete or ambiguous information requiring additional clarification.

\- Repetitive administrative work involved in reviewing and responding to requests.

\- Limited visibility of assessment decisions and request activity.



ServiceFlow AI explores how generative AI can support the initial assessment process while retaining human accountability for operational decisions.



\## 3. Solution \& Key Capabilities



The platform provides an end-to-end demonstration workflow, from service request submission through AI-assisted assessment and human review.



\### AI-powered request analysis



The application uses Google Gemini to analyse submitted requests and generate structured recommendations.



Capabilities include:



\- \*\*Request classification:\*\* Suggests service categories and subcategories.

\- \*\*Priority assessment:\*\* Recommends Low, Medium, High or Critical priority with supporting reasoning.

\- \*\*Department recommendation:\*\* Suggests the relevant service team.

\- \*\*Information extraction:\*\* Identifies relevant request details.

\- \*\*Missing information detection:\*\* Highlights information that may be needed for further assessment.

\- \*\*Ambiguity detection:\*\* Identifies unclear descriptions and recommends clarification.

\- \*\*Risk identification:\*\* Highlights potential safety, accessibility, environmental and public-risk concerns.

\- \*\*AI-generated summaries:\*\* Produces concise summaries of submitted requests.

\- \*\*Suggested responses:\*\* Prepares draft acknowledgement messages for staff review.



\### Human-in-the-loop review



AI-generated recommendations are not treated as final operational decisions.



The platform demonstrates:



\- Human review and approval of AI-generated assessments.

\- Ability to amend recommended priorities, departments and request details.

\- Request status management.

\- Additional review requirements for critical, ambiguous and potentially hazardous requests.



\### Operational visibility



The application also demonstrates:



\- Request management and filtering.

\- Dashboard reporting and visualisations.

\- Activity and audit history.

\- AI confidence information and safety indicators.

\- A governance section outlining responsible AI principles and system limitations.



\## 4. Application Screenshots



The following screenshots demonstrate the working application and its main capabilities.



\### Dashboard



![ServiceFlow AI Dashboard](docs/screenshots/01-dashboard.png)



Provides an overview of submitted requests, priorities and operational activity.



\### AI Triage Results



![AI Triage Results](docs/screenshots/02-ai-triage-result.png)



Demonstrates AI-generated request classification, priority recommendations, summaries and suggested actions.



\### Critical Safety Scenario



![Critical Safety Case](docs/screenshots/03-critical-safety-case.png)



Demonstrates how a potentially serious safety-related request can be flagged for critical priority and additional human review.



\### Incomplete Request Detection



![Incomplete Request](docs/screenshots/04-incomplete-request.png)



Shows how the application identifies missing information that may be required before a request can be assessed.



\### Audit \& Activity Tracking



![Audit Activity](docs/screenshots/05-audit-activity.png)



Demonstrates the recording of request activity, actions and timestamps.



\### Governance \& Responsible AI



![Governance](docs/screenshots/06-governance.png)



Outlines human oversight, AI limitations, responsible use and governance considerations.



\## 5. High-Level Solution Architecture



The application demonstrates an integrated workflow involving a user interface, backend services and a generative AI service.



\*\*Conceptual workflow:\*\*



User submits service request  

â†“  

Application captures request information  

â†“  

AI-assisted analysis using Google Gemini  

â†“  

Structured assessment and recommendations  

â†“  

Human review and approval  

â†“  

Request management and activity tracking



The architecture separates the user-facing application from the AI service integration and incorporates validation and controlled handling of AI-generated results.



\## 6. Technology Stack



| Technology | Application |

|---|---|

| React 19 | Frontend application |

| TypeScript | Application development |

| Vite | Frontend tooling |

| Node.js | Backend runtime |

| Express | Backend services |

| Google Gemini API | Generative AI analysis |

| Google GenAI SDK | AI integration |

| Recharts | Dashboard visualisations |

| Lucide React | User interface icons |

| Git \& GitHub | Version control and project management |



\## 7. Testing \& Validation



Four demonstration scenarios were successfully tested.



| Scenario | Testing objective | Observed result |

|---|---|---|

| Damaged footpath | Assess classification, priority and potential safety risks. | Successful AI analysis and human review workflow. |

| Critical safety issue | Assess critical priority and safety escalation recommendations. | Critical recommendation, safety warning and human review requirement. |

| Incomplete request | Identify missing information. | Missing information successfully identified. |

| Ambiguous request | Recognise unclear descriptions. | Ambiguity detected and clarification recommended. |



The application was also tested for browser refresh persistence, including submitted requests, review status and recorded activity.



These tests demonstrate functional scenarios and workflow behaviour. They are not a formal independent evaluation of model accuracy or production performance.



\## 8. Security \& Responsible AI



Security and responsible AI considerations were incorporated during development.



\### Security considerations



\- Gemini API calls are handled through the backend.

\- API credentials are configured through server-side environment variables.

\- Input validation and controlled error handling are implemented.

\- Environment files are excluded from version control.

\- AI responses are validated before being used by the application.



A nine-point development-stage source-code security review was conducted in Google AI Studio. All nine checks were reported as passing following remediation of an error-handling and logging issue.



This was a development-level review, not an independent penetration test, external security assessment or production security certification.



\### Responsible AI considerations



The project incorporates the following principles:



\- Human oversight and accountability.

\- Review of critical and potentially hazardous requests.

\- Identification of missing information rather than inventing details.

\- Clear distinction between AI recommendations and confirmed decisions.

\- Staff review of AI-generated communications.

\- Consideration of privacy, governance and operational risk.



\## 9. Project Scope \& Limitations



ServiceFlow AI is a functional demonstration MVP, not a production-ready enterprise or council platform.



The current demonstration:



\- Uses synthetic service request data and fictional sample procedures.

\- Does not connect to live council systems.

\- Does not integrate with production CRM, case-management or asset-management platforms.

\- Does not use a central production database.

\- Does not include production authentication or staff role-based access controls.

\- Does not send actual resident notifications or dispatch service teams.

\- Requires human validation of AI-generated recommendations.



These limitations are acknowledged as part of the project's scope and provide opportunities for future development.



\## 10. Potential Future Enhancements



Potential development opportunities include:



\- Integration with enterprise CRM and case-management platforms.

\- Secure centralised data storage and role-based access controls.

\- Workflow automation for request routing following staff approval.

\- Integration with enterprise reporting and analytics platforms.

\- Expanded knowledge-base retrieval and document management.

\- AI quality evaluation, monitoring and governance controls.

\- Accessibility testing and user acceptance testing.



Any future implementation would require appropriate security, privacy, governance, integration and operational assessments.



\## 11. Skills Demonstrated



This independent project demonstrates practical experience and capabilities across:



\- Identifying business process improvement opportunities.

\- Translating operational challenges into application requirements.

\- Applied generative AI and API integration.

\- Full-stack application development.

\- AI-assisted workflow design.

\- Human-in-the-loop process design.

\- Testing and validation of functional scenarios.

\- Security awareness and responsible AI considerations.

\- Technical problem-solving and independent delivery.



\---



\*\*Project:\*\* ServiceFlow AI â€“ AI-Powered Service Request Triage \& Automation Platform



\*\*Developer:\*\* Independently designed and developed as a portfolio demonstration.



\*\*Purpose:\*\* To demonstrate how practical AI and automation solutions can support operational efficiency, empower staff and contribute to improved service delivery.



\*\*Note:\*\* This is an independent demonstration project and is not affiliated with, endorsed by or deployed by any local government organisation.





