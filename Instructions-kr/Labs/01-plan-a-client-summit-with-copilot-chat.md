---
lab:
    title: 'Microsoft Copilot Chat으로 고객 서밋 계획하기'
    description: 'Microsoft Copilot Chat으로 동향을 조사하고, 세션 아이디어와 시각적 일정을 만들고, 기획 문서 초안을 작성하고, Copilot Pages에서 협업합니다.'
    duration: 30
    level: 100
    islab: true
    status: 'in-development'
    targetDate: '2027-03-01'
---

# Microsoft Copilot Chat으로 고객 서밋 계획하기

## 시나리오

중견 컨설팅 회사에서 비즈니스 운영을 담당하고 있다고 가정합니다. 관리자로부터 다가오는 고객 혁신 서밋(Client Innovation Summit)의 기획을 이끌어 달라는 요청을 받았습니다. Copilot Chat으로 인사이트를 수집하고, 아이디어를 도출하고, 일정을 시각화하고, 기획 문서를 작성·요약하고, 동료들과 협업합니다.

이 실습을 마치면 다음 작업을 수행할 수 있습니다.

- Copilot Chat으로 업계 동향을 조사하고 아이디어를 도출합니다.
- Copilot Chat으로 행사 일정을 시각화하고 이미지를 생성합니다.
- 기획 문서 초안을 작성하고 파일로 내보냅니다.
- 업로드한 파일을 요약하고 후속 이메일 초안을 작성합니다.
- Copilot Pages의 공유 페이지에서 협업합니다.

이 실습을 완료하는 데 약 **30분**이 소요됩니다.

> **팁**: 이 실습의 목적은 단계를 정확히 따라 하는 것보다 Copilot Chat 사용에 익숙해지는 데 있습니다. 실제로 기획하고 싶은 행사나 프로젝트가 있다면 고객 혁신 서밋 예제 대신 사용해도 됩니다. 예시 프롬프트를 그대로 입력하기보다 필요에 맞게 수정하거나 직접 만든 프롬프트를 사용해 봅니다.

## 시작하기 전에

다음 항목이 필요합니다.

- Copilot Chat에 액세스할 수 있는 Microsoft 365 테넌트 계정. 이 실습용 자격 증명은 테넌트 제공업체에서 제공합니다.
- 테넌트 제공업체에서 제공하는 가상 머신에 대한 액세스 권한.

> **참고**: 이 작업들은 조직 데이터 전반이 아니라 공개 웹 콘텐츠를 바탕으로 수행하도록 설계되었습니다. **Work IQ**를 사용할 수 있다면 시작하기 전에 끕니다. Work IQ의 사용 가능 여부와 기본 상태는 라이선스 등급과 조직 설정에 따라 다릅니다. Work IQ 컨트롤이 표시되지 않으면 별도의 조치가 필요하지 않습니다.

가상 머신에 로그인하고 Microsoft Copilot 웹앱을 열어 시작합니다.

1. 테넌트 제공업체에서 제공한 가상 머신에 로컬 **Administrator** 계정과 암호 `Pa55w.rd`로 로그인합니다.

1. Windows 작업 표시줄에서 **Microsoft Edge**를 선택합니다.

1. 주소 표시줄에 `https://copilot.cloud.microsoft`를 입력하고 **로그인(Sign in)**을 선택하여 Microsoft Copilot을 엽니다.

1. **로그인(Sign-in)** 화면에서 테넌트 제공업체에서 제공한 userx@yourtenant.onmicrosoft.com을 입력하고 **다음(Next)**을 선택합니다.

1. **암호 입력(Enter password)** 화면에서 테넌트 제공업체에서 제공한 암호를 입력한 다음 **로그인**을 선택합니다.

1. **로그인 상태를 유지하시겠습니까?(Stay signed in?)**라는 메시지가 표시되면 **다시 표시 안 함(Don't show this again)** 확인란을 선택한 다음 **예(Yes)**를 선택합니다.

1. 시작 메시지가 표시되면 건너뜁니다.

1. Microsoft Copilot 웹앱이 열립니다.

이제 작업 1을 시작할 준비가 되었습니다.

## 작업 1: 행사 기획에 필요한 업계 동향 요약하기

Copilot Chat으로 웹에서 서밋과 관련된 주요 혁신 동향을 빠르게 파악하는 방법을 살펴봅니다. 고객의 관심을 끌 수 있는 의미 있는 주제를 중심으로 행사 일정을 구성하기 위한 기초 작업입니다.

1. Copilot Chat 하단의 프롬프트 입력란에 다음 영문 또는 한국어 프롬프트 중 하나를 입력합니다.

    ```prompt
    What are the top three innovation trends in [your industry] for 2026 and how can they shape the agenda for a client summit?
    ```

    ```prompt
    2026년 [your industry] 분야의 주요 혁신 동향 세 가지는 무엇이며, 이를 고객 서밋의 일정 구성에 어떻게 반영할 수 있나요?
    ```

   > **참고**: [your industry]를 원하는 업종으로 바꿉니다.

1. 프롬프트 입력란 오른쪽 하단의 **보내기(Send, 화살표 아이콘)**를 선택하거나 키보드의 **Enter** 키를 누릅니다.

1. Copilot이 제공한 정보를 검토하고 필요하면 프롬프트를 수정합니다.

## 작업 2: 세션 아이디어 도출 및 초안 작성하기

방금 조사한 동향을 바탕으로 Copilot을 사용하여 흥미롭고 관련성 높은 세션 제목과 설명을 구상합니다. 조사한 인사이트를 행사 참가자에게 가치를 제공하는 구체적인 프로그램으로 발전시킵니다.

1. 같은 Copilot 채팅에서 다음 영문 또는 한국어 프롬프트 중 하나를 입력합니다.

    ```prompt
    Based on those trends, suggest 5 engaging session titles and write short descriptions for a client innovation summit.
    ```

    ```prompt
    이 동향을 바탕으로 고객 혁신 서밋에 어울리는 흥미로운 세션 제목 5개와 각 세션의 간단한 설명을 작성해 주세요.
    ```

1. **보내기**를 선택하고 Copilot이 제공한 정보를 검토한 뒤 필요하면 프롬프트를 수정합니다.

1. 다음 영문 또는 한국어 후속 프롬프트 중 하나를 입력합니다.

    ```prompt
    Make the descriptions more compelling by using an energizing and professional tone.
    ```

    ```prompt
    활기차고 전문적인 어조로 설명을 더 매력적으로 다듬어 주세요.
    ```

1. **보내기**를 선택하고 Copilot이 제공한 정보를 검토한 뒤 필요하면 프롬프트를 수정합니다.

## 작업 3: 행사 일정 시각화 및 로고 만들기

Copilot Chat을 사용하면 텍스트 기반 아이디어를 시각적 콘텐츠로 빠르게 바꿀 수 있습니다. 서밋의 시간표를 만들고 주제를 반영한 로고를 생성합니다. 이 콘텐츠를 홍보물과 행사 자료에 활용하여 관심과 참여를 높일 수 있습니다.

1. 같은 Copilot 채팅에서 다음 영문 또는 한국어 프롬프트 중 하나를 입력합니다.

   ```prompt
   Create an agenda timeline for a 1-day summit focused on [trend] with an introduction, closing, sessions at 9:00 AM, 11:00 AM, 1:30 PM, and 3:00 PM, two mini breaks, and an hour break for lunch in a table format.
   ```

   ```prompt
   [trend]를 주제로 하는 하루 일정의 서밋 시간표를 표로 만들어 주세요. 도입과 마무리, 오전 9시·오전 11시·오후 1시 30분·오후 3시에 시작하는 세션, 짧은 휴식 두 번, 점심시간 한 시간을 포함해 주세요.
   ```

   > **참고**: [trend]를 작업 1에서 확인한 동향 중 하나로 바꿉니다.

1. **보내기**를 선택하고 Copilot이 제공한 정보를 검토한 뒤 필요하면 프롬프트를 수정합니다.

1. 다음 영문 또는 한국어 후속 프롬프트 중 하나를 입력합니다.

   ```prompt
   Create a simple and modern logo for this client innovation summit.
   ```

   ```prompt
   이 고객 혁신 서밋을 위한 단순하고 현대적인 로고를 만들어 주세요.
   ```

1. **보내기**를 선택하고 Copilot이 제공한 이미지를 검토한 뒤 필요하면 프롬프트를 수정합니다.

## 작업 4: 서밋 기획 문서 초안 작성하기

행사의 구조와 아이디어를 정리했으므로 Copilot Chat으로 Word 문서에 넣을 기획 개요를 작성합니다. 이 문서는 목표, 세션 세부 사항, 성공 지표를 한곳에 담아 프로젝트의 기준 문서 역할을 합니다.

1. 같은 Copilot 채팅에서 다음 영문 또는 한국어 프롬프트 중 하나를 입력합니다.

   ```prompt
   Create a 1-page planning brief for this client innovation summit that includes: goals, audience, session themes, and key planning milestones.
   ```

   ```prompt
   이 고객 혁신 서밋의 목표, 대상 참석자, 세션 주제, 주요 기획 마일스톤을 포함하는 1페이지 분량의 기획 개요를 작성해 주세요.
   ```

1. **보내기**를 선택하고 Copilot이 제공한 정보를 검토한 뒤 필요하면 프롬프트를 수정합니다.

1. 다음 영문 또는 한국어 후속 프롬프트 중 하나를 입력합니다.

   ```prompt
   Add a section summarizing anticipated outcomes and success metrics for the event.
   ```

   ```prompt
   행사의 예상 성과와 성공 지표를 요약하는 섹션을 추가해 주세요.
   ```

1. **보내기**를 선택하고 Copilot이 제공한 정보를 검토한 뒤 필요하면 프롬프트를 수정합니다.

1. 이어서 이 정보를 Word 문서로 만들도록 Copilot에 요청합니다. 다음 영문 또는 한국어 프롬프트 중 하나를 입력합니다.

   ```prompt
   Create a Word document of this planning brief.
   ```

   ```prompt
   이 기획 개요를 Word 문서로 만들어 주세요.
   ```

1. 생성된 문서 미리 보기에서 **Word에서 열기(Open in Word)**를 선택합니다.

1. 메시지가 표시되면 테넌트 제공업체에서 제공한 자격 증명으로 로그인합니다.

1. 웹용 Word에서 문서를 검토합니다.

1. 왼쪽 상단에서 문서 이름을 선택하고 필요하면 새 이름(예: **`Client Summit Planning Brief`(고객 서밋 기획 개요)**)을 입력한 다음 **Enter** 키를 누릅니다. Word가 변경된 이름으로 문서를 자동 저장합니다.

1. **파일(File)** > **복사본 만들기(Create a Copy)** > **복사본 다운로드(Download a Copy)**를 선택하여 문서를 컴퓨터에 저장합니다.

1. Copilot Chat 대화로 돌아가 작업 5를 진행합니다.

## 작업 5: 파일 분석 및 콘텐츠 생성하기

작업 4에서 만든 기획 개요를 Copilot으로 요약하고 내부 커뮤니케이션 초안을 생성합니다. 문서를 이해하기 쉽고 바로 활용할 수 있는 콘텐츠로 바꾸어 시간을 절약하는 방법을 살펴봅니다.

1. Copilot Chat 대화에서 계속 진행합니다. 작업 4에서 만든 **Client Summit Planning Brief** 파일이 첨부되어 있는지 확인한 다음, 다음 영문 또는 한국어 프롬프트 중 하나를 입력합니다.

    ```prompt
    Summarize the key points from this planning brief into only 5 condensed bullet points.
    ```

    ```prompt
    이 기획 개요의 핵심 내용을 간결한 글머리 기호 항목 5개로만 요약해 주세요.
    ```

1. **보내기**를 선택하고 Copilot이 생성한 요약을 검토합니다.

1. 필요하면 프롬프트를 수정하고 갱신된 응답을 검토합니다.

1. 다음 영문 또는 한국어 후속 프롬프트 중 하나를 입력합니다.

    ```prompt
    Write a follow-up email to the planning team with these highlights and the next step.
    ```

    ```prompt
    이 주요 내용과 다음 단계를 포함하여 기획팀에 보낼 후속 이메일을 작성해 주세요.
    ```

1. **보내기**를 선택하고 Copilot이 제공한 정보를 검토한 뒤 필요하면 프롬프트를 수정합니다.

## 작업 6: Copilot Pages에서 협업하기

Copilot Pages를 사용하여 작업 5의 이메일 초안을 협업 공간으로 전환합니다. 여러 팀원이 실시간으로 콘텐츠를 다듬는 방식을 체험할 수 있습니다.

1. **작업 5**의 마지막 Copilot 응답 또는 원하는 응답 아래에서 추가 옵션 **(...)** > **Pages에서 편집(Edit in Pages)**을 선택하여 정보를 Copilot Pages로 복사합니다.

1. Copilot Chat의 오른쪽 창에 새 Copilot 페이지가 열리면 다음 작업을 살펴봅니다.

    - 페이지 상단에서 새 제목을 지정합니다.
    - 페이지 안의 원하는 위치를 클릭하여 콘텐츠를 추가로 입력합니다.
    - 이전 또는 새 Copilot Chat 응답 하단에서 추가 옵션 **(...)** > **페이지에 추가(Add to page)**를 선택하여 응답을 페이지에 추가합니다.
    - **"/"**를 입력하여 표나 체크리스트 같은 콘텐츠 블록을 삽입합니다.
    - **@**로 동료를 멘션하거나 멘션하는 상황을 체험합니다. 이름을 추가할 때 표시되는 메시지에서 **(+)** > **선택한 사용자와 공유(Share with selected)** > **공유 및 알림(Share and notify)**을 선택하여 액세스 권한을 부여합니다.
    - 필요하면 페이지 오른쪽 상단의 **공유(Share)** 아이콘을 선택한 다음 링크를 복사하는 두 가지 옵션 중 하나를 선택하여 페이지를 공유합니다.

## 선택 작업 7: 학습 내용 돌아보기

같은 Copilot 채팅에서 다음 영문 또는 한국어 프롬프트 중 하나를 입력합니다.

```prompt
Create a checklist of what I learned today using Copilot Chat and how I can apply it to my [role].
```

```prompt
오늘 Copilot Chat으로 배운 내용과 이를 내 [role] 업무에 적용할 방법을 체크리스트로 만들어 주세요.
```

> **참고**: [role]을 자신의 역할로 바꿉니다.

## 요약

이 실습에서는 Microsoft Copilot Chat으로 업계 동향을 조사하고, 세션 아이디어를 도출하고, 행사 시간표를 시각화하고, 로고를 생성했습니다. 또한 기획 문서 초안을 작성해 내보내고, 파일의 핵심 내용을 요약하고, 후속 이메일 초안을 작성하고, Copilot Pages의 공유 페이지에서 협업했습니다. 여러 Copilot 환경을 오가며 프롬프트를 다듬어 초기 조사부터 공유 가능한 결과물까지 프로젝트를 발전시키는 과정을 연습했습니다.
