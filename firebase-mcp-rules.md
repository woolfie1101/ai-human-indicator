## Firebase MCP: Available Capabilities

This document outlines the tools available to Firebase Multi-Agent Control Programs (MCPs). These tools allow AI agents to perform various tasks across different Firebase services.

---

### 🚀 Core
| 도구 이름 | 설명 |
| :--- | :--- |
| **firebase_get_project** | 현재 활성 상태인 Firebase 프로젝트 정보를 가져옵니다. |
| **firebase_list_apps** | 현재 Firebase 프로젝트에 등록된 앱을 가져옵니다. |
| **firebase_get_admin_sdk_config** | 현재 프로젝트의 Admin SDK 구성을 가져옵니다. |
| **firebase_list_projects** | 지정된 총 개수까지 Firebase 프로젝트 목록을 가져옵니다. |
| **firebase_get_sdk_config** | 지정된 플랫폼의 Firebase SDK 구성 정보를 가져옵니다. |
| **firebase_create_project** | 새 Firebase 프로젝트를 만듭니다. |
| **firebase_create_app** | Firebase 프로젝트에 웹, iOS 또는 Android용 새 앱을 만듭니다. |
| **firebase_create_android_sha** | 기존 Android 앱에 SHA 인증서 해시를 추가합니다. |
| **firebase_consult_assistant** | Firebase 질문에 답변하도록 특별히 개선된 AI 어시스턴트에게 질문을 보냅니다. |
| **firebase_get_environment** | 현재 인증된 사용자, 프로젝트 디렉터리, 활성 프로젝트 등을 비롯하여 현재 Firebase 환경에 관한 정보를 가져옵니다. |
| **firebase_update_environment** | Firebase 환경 구성을 업데이트합니다. |
| **firebase_init** | 작업공간에서 선택한 Firebase 기능을 초기화합니다. |

---

### 🔒 Auth (인증)
| 도구 이름 | 설명 |
| :--- | :--- |
| **auth_get_user** | 이메일, 전화번호, 또는 UID를 기반으로 사용자를 검색합니다. |
| **auth_disable_user** | UID를 기반으로 사용자를 사용 중지하거나 사용 설정합니다. |
| **auth_list_users** | 지정된 한도까지 프로젝트의 모든 사용자를 검색합니다. |
| **auth_set_claim** | 특정 사용자의 계정에 커스텀 클레임을 설정합니다. |
| **auth_set_sms_region_policy** | 문자 메시지를 받을 수 있는 지역을 제한하도록 SMS 리전 정책을 설정합니다. |

---

### 💾 Firestore (데이터베이스)
| 도구 이름 | 설명 |
| :--- | :--- |
| **firestore_delete_document** | 전체 문서 경로를 기준으로 Firestore 문서를 삭제합니다. |
| **firestore_get_documents** | 전체 문서 경로를 기준으로 Firestore 문서를 하나 이상 검색합니다. |
| **firestore_list_collections** | Firestore 데이터베이스에서 컬렉션 목록을 가져옵니다. |
| **firestore_query_collection** | 컬렉션에서 Firestore 문서를 하나 이상 검색하고 필터링합니다. |
| **firestore_get_rules** | 현재 프로젝트의 활성 Firestore 보안 규칙을 검색합니다. |
| **firestore_validate_rules** | 제공된 Firestore 규칙 소스의 유효성을 검사합니다. |

---

### 🌐 Data Connect (데이터 연결)
| 도구 이름 | 설명 |
| :--- | :--- |
| **dataconnect_list_services** | 현재 프로젝트에서 사용할 수 있는 Data Connect 서비스를 나열합니다. |
| **dataconnect_generate_schema** | 사용자의 앱 설명을 기반으로 Data Connect 스키마를 생성합니다. |
| **dataconnect_generate_operation** | 현재 배포된 스키마를 기반으로 단일 GraphQL 쿼리 또는 변형을 생성합니다. |
| **dataconnect_get_schema** | 프로젝트의 Data Connect 스키마에 관한 정보를 검색합니다. |
| **dataconnect_get_connectors** | 클라이언트 SDK에서 액세스할 수 있는 사전 정의된 GraphQL 쿼리가 포함된 커넥터를 가져옵니다. |
| **dataconnect_execute_graphql** | Data Connect 서비스 또는 에뮬레이터에 대해 임의의 GraphQL을 실행합니다. |
| **dataconnect_execute_graphql_read** | 데이터를 쓸 수 없는 GraphQL 쿼리를 실행합니다. |
| **dataconnect_execute_mutation** | Data Connect 변형을 실행하여 데이터를 읽고 쓸 수 있습니다. |
| **dataconnect_execute_query** | Data Connect 쿼리를 실행합니다. 데이터를 쓸 수 없습니다. |

---

### 🗄️ Storage (스토리지)
| 도구 이름 | 설명 |
| :--- | :--- |
| **storage_get_rules** | 현재 프로젝트의 활성 스토리지 보안 규칙을 검색합니다. |
| **storage_validate_rules** | 제공된 스토리지 규칙 소스의 유효성을 검사합니다. |
| **storage_get_object_download_url** | Firebase Storage 객체의 다운로드 URL을 검색합니다. |

---

### 📱 Messaging (메시징)
| 도구 이름 | 설명 |
| :--- | :--- |
| **messaging_send_message** | Firebase 클라우드 메시징 등록 토큰 또는 주제에 메시지를 전송합니다. |

---

### ⚙️ Remote Config (원격 구성)
| 도구 이름 | 설명 |
| :--- | :--- |
| **remoteconfig_get_template** | 프로젝트의 원격 구성 템플릿을 가져옵니다. |
| **remoteconfig_publish_template** | 프로젝트의 새 원격 구성 템플릿을 게시합니다. |
| **remoteconfig_rollback_template** | 프로젝트의 특정 버전으로 원격 구성 템플릿을 롤백합니다. |

---

### 💥 Crashlytics (충돌 보고)
| 도구 이름 | 설명 |
| :--- | :--- |
| **crashlytics_list_top_issues** | 애플리케이션에서 발생한 Crashlytics의 주요 비정상 종료를 나열합니다. |

---

### ☁️ App Hosting (앱 호스팅)
| 도구 이름 | 설명 |
| :--- | :--- |
| **apphosting_fetch_logs** | 지정된 App Hosting 백엔드의 최신 로그를 가져옵니다. |
| **apphosting_list_backends** | 현재 프로젝트의 App Hosting 백엔드 목록을 가져옵니다. |