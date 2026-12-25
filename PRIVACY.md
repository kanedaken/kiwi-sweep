# Kiwi Sweep (구 Chat Tidy) 개인정보 처리 안내

2026년 12월 12일 · Kiwi Sweep 0.5.2 · Chat Tidy 0.5.1 · Kaneda Ken

## 접근하는 정보와 목적

확장은 gemini.google.com, claude.ai, chatgpt.com에서 작동합니다. 정리창을 열면 계정 표시 정보를 읽어 계정 전환을 확인합니다. 목록과 미리보기를 요청하면 대화 ID, 제목, 주소, 고정 상태와 화면에 표시되는 질문을 읽습니다. 삭제를 확인하면 선택한 대화의 메뉴와 확인창을 조작하고 결과를 확인합니다.

## 저장과 삭제

직접 선택한 화면 언어는 확장 로컬 저장소에 보관합니다. 사용 설명서와 번역은 확장에 포함되며 외부 번역 서비스로 대화를 보내지 않습니다.

- Gemini에서는 이메일을 브라우저에서 SHA-256으로 변환한 값을 계정 구분 키로 사용합니다. 해시는 익명성을 보장하지 않습니다. 대화 ID, 분류 및 삭제 처리 상태를 확장 로컬 저장소에 보관합니다. 일반 설치에서는 확장을 제거해 저장값을 지울 수 있습니다. 임시 개발 설치의 보관 동작은 브라우저에 따라 다릅니다.
- Claude와 ChatGPT의 분류 및 세 사이트의 질문 미리보기는 탭 메모리에만 둡니다. 정리창을 닫아도 메모리에 남을 수 있습니다. 탭을 닫거나 페이지를 새로고침하면 해제됩니다.
- 분류표를 내보내면 기기에 제목, ID, 대화 주소, 분류 및 상태가 포함된 JSON 파일이 저장됩니다. 파일을 삭제할 때까지 남으며 확장을 제거해도 자동 삭제되지 않습니다.

## 전송과 공유

확장은 별도 서버, 분석 도구, 광고 SDK를 사용하지 않습니다. 개발자에게 대화 내용이나 분류 정보를 전송하거나 판매하지 않습니다. 원문을 열거나 대화를 읽고 삭제하면 로그인된 해당 서비스와 브라우저 사이에 요청이 발생합니다. 각 서비스의 처리 및 보존 정책은 별도로 적용됩니다.

팝업의 자율 후원 링크는 직접 클릭할 때만 Ko-fi를 엽니다. 주소에 대화 정보나 계정 식별자를 첨부하지 않습니다. 후원에는 Ko-fi와 결제 제공자의 개인정보 처리방침이 적용됩니다. 확장에서 결제 정보를 받지 않습니다.

문의는 배포처에 표시된 개발자 연락처를 이용하세요. 공개 문의에 대화 본문, 계정 정보, 분류표를 첨부하지 마세요.

## Kiwi Sweep Privacy Policy

December 12, 2026 · Kiwi Sweep 0.5.2 · Chat Tidy 0.5.1 · Kaneda Ken

Kiwi Sweep runs on chatgpt.com, claude.ai and gemini.google.com. When opened, it reads the visible profile label to detect account changes. At your request it reads chat IDs, titles, links, pin indicators and prompt previews. After confirmation it uses the site's controls to delete selected conversations.

The extension stores your language preference locally. On Gemini, a SHA-256 hash of the account email separates local records of chat IDs, decisions and deletion status. Hashing does not guarantee anonymity. Removing a normally installed extension clears its local storage. Claude and ChatGPT decisions and all prompt previews stay in tab memory until you reload or close the tab. Exported JSON files include titles, links, IDs and decisions and remain on your device until you delete them.

The developer does not receive, sell or share your chat data. There is no analytics or advertising SDK. Opening and deleting chats communicates with the relevant chat provider through its own website. Optional support links open Ko-fi only when clicked and do not include account or chat identifiers. Ko-fi and its payment providers apply their own policies. The extension does not receive payment details.

For questions, contact the support email in the store listing. Do not include private chats, account credentials or exported files.
