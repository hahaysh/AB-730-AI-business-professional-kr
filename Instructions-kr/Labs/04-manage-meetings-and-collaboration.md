---
lab:
    title: 'Microsoft Copilot으로 모임 및 협업 관리하기'
    description: 'Outlook과 Teams의 Copilot, Copilot Chat, Copilot Pages, Copilot Notebooks를 사용하여 모임을 준비하고, 내용을 기록하고, 후속 작업을 한곳에서 관리합니다.'
    duration: 25
    level: 100
    islab: true
    status: 'in-development'
    targetDate: '2027-03-01'
---

# Microsoft Copilot으로 모임 및 협업 관리하기

## 시나리오

이 실습에서는 Microsoft Copilot으로 프로젝트 점검 모임을 준비하고, 모임 내용을 기록·요약하고, 후속 이메일 초안을 작성하고, 프로젝트의 의사결정 사항을 공유 페이지와 전자 필기장에 모아 관리합니다.

이 실습을 마치면 다음 작업을 수행할 수 있습니다.

- Outlook의 Copilot으로 모임 초대 초안을 작성하고 모임을 만듭니다.
- Teams의 Copilot으로 실시간 모임을 기록하고 요약합니다.
- Copilot Chat으로 모임 요약을 바탕으로 후속 커뮤니케이션 초안을 작성합니다.
- Copilot Pages와 Copilot Notebooks로 프로젝트의 의사결정 사항과 참조 자료를 한곳에 모읍니다.

이 실습을 완료하는 데 약 **25분**이 소요됩니다.

> **팁**: 이 실습의 목적은 단계를 정확히 따라 하는 것보다 Outlook, Teams, Microsoft Copilot 앱에서 Copilot을 사용하는 데 익숙해지는 것입니다. 예시를 그대로 입력하기보다 직접 만든 프롬프트를 사용해 봅니다. LaunchPad 예제 대신 실제 프로젝트를 사용하고 싶다면 이후 단계에서 LaunchPad라는 이름과 이전 작업의 세부 정보를 참조한다는 점에 유의합니다. 실제 프로젝트에 맞게 프롬프트를 수정해야 합니다.

## 시작하기 전에

다음 항목이 필요합니다.

- Microsoft 365 Copilot 라이선스가 있는 Microsoft 365 계정.
- 웹 또는 데스크톱 앱에서 Outlook, Teams, Microsoft Copilot에 액세스할 수 있는 환경.

## 작업 1: Outlook에서 모임 준비하기

LaunchPad라는 가상의 프로젝트 점검을 이끌고 있으며, 보낼 모임 초대를 준비해야 합니다.

1. Outlook을 열고 일정을 선택한 다음 오른쪽 상단의 **Copilot** 아이콘을 선택하여 Copilot 창을 엽니다.

1. [time]을 현재 시각에서 최소 5분 이후의 구체적인 시각으로 바꾸어 다음 영문 또는 한국어 프롬프트 중 하나를 입력하고 전송합니다.

    ```prompt
    Create a Teams meeting invite for a 15-minute LaunchPad project check-in today at [time], with only me as the attendee. Include an agenda covering progress updates, open blockers, and next steps.
    ```

    ```prompt
    오늘 [time]에 15분 동안 진행할 LaunchPad Project Check-In 모임의 Teams 초대장을 만들어 주세요. 참석자는 나만 지정하고, 진행 상황 공유, 해결되지 않은 장애 요인, 다음 단계를 다루는 안건을 포함해 주세요.
    ```

1. Copilot이 제안한 모임 세부 정보를 검토한 다음 **만들기(Create)**를 선택하여 일정에 모임을 만듭니다.

1. 일정에서 **`LaunchPad Project Check-In`(LaunchPad 프로젝트 점검)** 모임이 지정한 시각에 생성되었는지 확인합니다.

## 작업 2: Teams의 Copilot으로 실시간 모임 기록하기

방금 예약한 모임을 진행하며 Copilot이 실시간으로 모임 내용을 기록하는 방식을 살펴봅니다. 혼자 진행하는 실습이므로 주최자이자 유일한 참석자 역할을 맡습니다.

1. Teams를 열고 일정을 선택한 다음 예약한 LaunchPad Project Check-In 모임을 찾습니다. 모임을 선택한 다음 **편집(Edit)**을 선택하여 모임 세부 정보를 엽니다.

1. **Teams 모임(Teams meeting)** 옵션이 꺼져 있으면 켠 다음 **저장(Save)**을 선택하여 모임 세부 정보를 갱신합니다.

1. 일정에서 LaunchPad Project Check-In 모임을 선택하고 **참가(Join)** > **지금 참가(Join now)**를 선택하여 모임을 시작합니다.

1. 모임 도구 모음에서 **더 보기(More, •••)** 아이콘을 선택한 다음 **녹음/녹화 및 전사(Record and Transcribe)** > **녹음/녹화 시작(Start recording)**을 선택합니다.

1. **녹음/녹화 및 전사 시작(Start recording and transcription)** 대화 상자에서 적절한 발화 언어를 선택하고 **추가 옵션(More options)**에서 녹음/녹화할 대상을 선택한 다음 **확인(Confirm)**을 선택합니다.

1. 모임이 시작되면 전사할 내용이 생기도록 프로젝트 진행 상황을 짧게 소리 내어 말합니다. 예를 들어 다음 영문 또는 한국어 예시 중 하나를 사용합니다.

    ```prompt
    This week we finished the login redesign, but we're blocked on the payment integration until the vendor sends updated API documentation. Next step is to follow up with the vendor and target a fix by Friday.
    ```

    ```prompt
    이번 주에 로그인 재설계를 마쳤지만, 공급업체가 갱신된 API 문서를 보내기 전까지 결제 연동 작업이 막혀 있습니다. 다음 단계는 공급업체에 후속 연락을 하고 금요일까지 해결하는 것을 목표로 진행하는 것입니다.
    ```

1. 모임 도구 모음에서 Copilot 아이콘을 선택한 다음 영문 또는 한국어 프롬프트 중 하나를 입력합니다.

    ```prompt
    What are the key takeaways so far?
    ```

    ```prompt
    지금까지 논의한 핵심 내용은 무엇인가요?
    ```

1. Copilot의 응답을 검토한 다음 영문 또는 한국어 후속 질문 중 하나를 입력합니다.

    ```prompt
    What blockers were mentioned?
    ```

    ```prompt
    어떤 장애 요인이 언급되었나요?
    ```

1. **나가기(Leave)**를 선택하여 모임을 종료합니다.

> **참고**: Copilot이 모임에 대한 전체 인사이트를 제공하려면 저장된 대화 내용이 필요합니다. 조직 정책상 전사가 허용되지 않더라도 위의 진행 상황 예시를 참조 텍스트로 사용하여 나머지 작업을 진행할 수 있습니다.

## 작업 3: 모임 요약 검토하기

1. Teams 일정에서 방금 마친 모임을 선택합니다.

1. **요약 보기(View recap)**를 선택하여 모임 요약을 엽니다.

1. **AI 요약(AI summary)**을 선택하여 Copilot이 생성한 모임 노트와 후속 작업을 확인합니다.

## 작업 4: Copilot Chat으로 후속 커뮤니케이션 초안 작성하기

모임 요약이 준비되었으므로 LaunchPad 팀 전체에 모임 내용과 다음 단계를 알립니다.

1. 모임 도구 모음에서 Copilot 단추를 선택하여 Copilot 창을 엽니다.

1. 슬래시(`/`)와 모임 이름을 입력하여 프롬프트에서 모임을 참조합니다. 다음 영문 또는 한국어 프롬프트 중 하나를 입력합니다.

    ```prompt
    Draft a follow-up email for the LaunchPad team summarizing /LaunchPad Project Check-In. Include the blocker about the payment integration vendor, and list the follow-up tasks with owners and due dates.
    ```

    ```prompt
    /LaunchPad Project Check-In 모임을 요약하여 LaunchPad 팀에 보낼 후속 이메일 초안을 작성해 주세요. 결제 연동 공급업체와 관련된 장애 요인을 포함하고, 후속 작업을 담당자 및 기한과 함께 나열해 주세요.
    ```

1. 초안을 검토한 다음 영문 또는 한국어 후속 프롬프트 중 하나로 다듬습니다.

    ```prompt
    Convert the follow-up tasks list into a table with columns for task, owner, and due date.
    ```

    ```prompt
    후속 작업 목록을 작업, 담당자, 기한 열이 있는 표로 바꿔 주세요.
    ```

## 작업 5: Copilot Pages로 공유 프로젝트 허브 만들기

프로젝트 계획을 이메일에만 남겨 두지 않고, 후속 커뮤니케이션을 팀 전체가 다시 찾아볼 수 있는 공유 페이지로 전환합니다.

1. Copilot의 마지막 응답 아래에서 **•••** 아이콘을 선택한 다음 **Pages에서 편집(Edit in Pages)**을 선택하여 후속 커뮤니케이션 내용을 새 Copilot 페이지로 복사합니다.

1. 페이지를 연 상태에서 다음 영문 또는 한국어 프롬프트 중 하나로 Copilot에 프로젝트 허브로 확장하도록 요청합니다.

    ```prompt
    Turn this into a collaborative LaunchPad project hub with sections for objectives, key milestones with a timeline, stakeholder roles and responsibilities, and a space for open questions or risks.
    ```

    ```prompt
    이 페이지를 LaunchPad 프로젝트의 협업 허브로 바꿔 주세요. 목표, 일정이 포함된 주요 마일스톤, 이해관계자의 역할과 책임, 미해결 질문이나 위험을 위한 공간을 포함해 주세요.
    ```

1. 생성된 페이지를 검토하고 미해결 질문 또는 위험 섹션에 결제 연동 장애 요인이 표시되는지 확인합니다.

1. 페이지는 자동 저장됩니다. 나중에 다시 찾으려면 Microsoft Copilot의 왼쪽 탐색 창에서 **라이브러리(Library)**를 선택한 다음 **페이지(Pages)**를 선택합니다.

## 작업 6: Copilot Notebooks로 프로젝트 지식 통합하기

마지막으로 모임 요약과 프로젝트 데이터를 한곳에 모아 팀원 누구나 프로젝트 상태에 관해 질문할 수 있도록 합니다.

1. Microsoft Copilot에서 **전자 필기장(Notebooks)**을 선택한 다음 **+ 새로 만들기(+ Create new)** 또는 **+ 새 전자 필기장(+ New notebook)**을 선택합니다.

1. 전자 필기장 이름을 **`LaunchPad Project Notebook`(LaunchPad 프로젝트 전자 필기장)**으로 지정하고 **다음(Next)**을 선택합니다.

1. **참조(References)**에서 LaunchPad Project Check-In 모임을 검색하고 결과에 표시되면 추가합니다. 이전 실습에서 만든 `Quarterly Sales Analysis` 통합 문서가 OneDrive에 저장되어 있다면 함께 추가합니다.

   > **참고**: 모임을 녹음/녹화하지 않았다면 검색 가능한 참조로 표시되지 않을 수 있습니다. 검색 결과에 표시되지 않으면 모임 채팅을 검색하여 참조로 추가해 봅니다. 그래도 찾을 수 없으면 통합 문서만 사용하여 계속 진행하거나, 전자 필기장을 만든 뒤 모임 요약 내용을 직접 붙여 넣어 추가합니다.

1. **만들기**를 선택합니다.

1. 전자 필기장의 채팅 입력란에 다음 영문 또는 한국어 프롬프트 중 하나를 입력합니다.

    ```prompt
    Summarize the current blockers and next steps for the LaunchPad project based on these references.
    ```

    ```prompt
    이 참조 자료를 바탕으로 LaunchPad 프로젝트의 현재 장애 요인과 다음 단계를 요약해 주세요.
    ```

1. 시작 메시지가 표시되면 건너뜁니다.

1. 추가한 참조 자료를 바탕으로 Copilot이 생성한 응답을 검토합니다.

1. 필요하면 **오디오 개요(Audio overview)**를 선택하여 전자 필기장 내용을 짧은 음성 요약으로 생성합니다.

## 요약

이 실습에서는 Outlook과 Teams의 Copilot, Copilot Chat, Copilot Pages, Copilot Notebooks를 사용하여 모임을 준비하고, 내용을 기록하고, 후속 작업을 한곳에 모았습니다. 여러 앱에서 정보를 따로 찾지 않고도 팀이 같은 내용을 공유할 수 있도록 했습니다. Copilot이 일정에 직접 작업을 수행하도록 요청하고, 실시간 모임 요약을 기록·검토하고, 모임 내용을 바탕으로 후속 커뮤니케이션 초안을 작성하고, 프로젝트 참조 자료를 공유 페이지와 전자 필기장에 모으는 과정을 연습했습니다.
