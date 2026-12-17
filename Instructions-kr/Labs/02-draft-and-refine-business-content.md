---
lab:
    title: 'Microsoft Copilot으로 비즈니스 콘텐츠 초안 작성 및 다듬기'
    description: 'Word의 Copilot, Researcher 에이전트, PowerPoint, Outlook을 사용하여 고객에게 공유할 사례 연구를 작성하고 다듬고 공유합니다.'
    duration: 20
    level: 100
    islab: true
    status: 'in-development'
    targetDate: '2027-03-01'
---

# Microsoft Copilot으로 비즈니스 콘텐츠 초안 작성 및 다듬기

## 시나리오

이 실습에서는 Microsoft Copilot으로 빈 문서에서 고객 사례 연구 초안을 작성하고, Researcher 에이전트의 조사 결과를 반영하여 내용을 보강하고, 프레젠테이션으로 변환하고, 이메일로 진행 상황을 공유합니다. 초기 아이디어를 고객이나 경영진에게 자신 있게 공유할 수 있는 콘텐츠로 발전시키는 과정을 연습합니다.

이 실습을 마치면 다음 작업을 수행할 수 있습니다.

- Word의 Copilot으로 빈 문서에서 콘텐츠 초안을 작성하고 다듬습니다.
- Researcher 에이전트로 외부 자료를 조사하고 반영합니다.
- PowerPoint의 Copilot으로 문서를 프레젠테이션으로 변환합니다.
- Outlook의 Copilot으로 진행 상황 공유 이메일 초안을 작성하고 코칭을 받습니다.

이 실습을 완료하는 데 약 **20분**이 소요됩니다.

> **팁**: 이 실습의 목적은 단계를 정확히 따라 하는 것보다 Copilot 사용에 익숙해지는 데 있습니다. 작업하고 싶은 실제 문서, 프레젠테이션 또는 이메일이 있다면 Northwind Traders 예제 대신 사용해도 됩니다. 예시 프롬프트를 그대로 입력하기보다 필요에 맞게 수정하거나 직접 만든 프롬프트를 사용해 봅니다.

## 시작하기 전에

다음 항목이 필요합니다.

- Microsoft 365 Copilot 라이선스가 있는 Microsoft 365 계정.
- 데스크톱 앱 또는 `https://m365.cloud.microsoft.com`의 [Microsoft 365](https://m365.cloud.microsoft.com)를 통해 웹에서 Word, PowerPoint, Outlook에 액세스할 수 있는 환경.
- `https://copilot.cloud.microsoft`의 [Microsoft Copilot](https://copilot.cloud.microsoft)에 대한 액세스 권한.

## 작업 1: Word에서 콘텐츠 초안 작성하기

마케팅 코디네이터로서 가상의 고객이 회사 제품으로 성과를 거둔 사례를 짧은 사례 연구로 작성해 달라는 요청을 받았습니다. 서식 파일이 없으므로 빈 문서에서 시작하여 Copilot의 도움으로 구조를 만듭니다.

1. Word를 열고 새 빈 문서를 만듭니다.

1. 메시지가 표시되면 테넌트 제공업체에서 제공한 자격 증명으로 로그인합니다.

1. Word 창 오른쪽 하단의 **Copilot** 아이콘을 선택하여 Copilot 창을 엽니다.

1. 메시지 입력란 위의 모드 드롭다운에서 **편집 허용(Allow editing)**을 선택합니다. 채팅으로만 응답하는 **채팅 전용(Chat only)** 모드와 달리 Copilot이 문서에 직접 변경 사항을 적용할 수 있습니다.

1. 다음 영문 또는 한국어 프롬프트 중 하나를 입력합니다.

    ```prompt
    Draft a customer case study for a fictional retail company called Northwind Traders that improved inventory forecasting after adopting our AI-powered analytics platform. Include an introduction, a challenge section, a solution section, and a results section.
    ```

    ```prompt
    당사의 AI 기반 분석 플랫폼을 도입한 뒤 재고 예측을 개선한 가상의 소매업체 Northwind Traders에 대한 고객 사례 연구 초안을 작성해 주세요. 소개, 과제, 솔루션, 성과를 다루는 Introduction, Challenge, Solution, Results 섹션을 포함해 주세요.
    ```

1. Copilot이 생성한 초안을 검토합니다.

1. 개선하고 싶은 문단을 선택한 다음 Copilot에 수정을 요청합니다. 예를 들어 다음 영문 또는 한국어 프롬프트 중 하나를 입력합니다.

    ```prompt
    Make this paragraph more concise—aim for two sentences.
    ```

    ```prompt
    이 문단을 두 문장 정도로 더 간결하게 다듬어 주세요.
    ```

1. 다음 영문 또는 한국어 프롬프트 중 하나로 독자에 맞게 어조를 조정하도록 요청합니다.

    ```prompt
    Rewrite this paragraph in a more confident, client-facing tone.
    ```

    ```prompt
    이 문단을 고객에게 전달하기 적합한, 더 자신감 있는 어조로 다시 작성해 주세요.
    ```

> **팁**: 응답이 너무 일반적이라면 고객의 업종, 규모 또는 구체적인 문제점 등 세부 정보를 프롬프트에 추가합니다.

1. 초안이 만족스러우면 **완료(Done)**를 선택한 다음 문서를 **`Northwind Case Study`(Northwind 사례 연구)**라는 이름으로 저장합니다.

## 작업 2: Researcher 에이전트로 조사 내용 추가하기

관리자는 사례 연구의 신뢰도를 높이기 위해 업계 전반의 동향도 한두 문장으로 추가해 달라고 요청했습니다. 직접 검색하는 대신 Researcher 에이전트로 웹의 최신 정보를 수집하고 요약합니다.

1. `https://copilot.cloud.microsoft`에서 [Microsoft Copilot](https://copilot.cloud.microsoft)을 엽니다.

1. 왼쪽 탐색 창의 고정된 에이전트 목록에서 **리서처(Researcher)**를 선택합니다.

1. 다음 영문 또는 한국어 프롬프트 중 하나를 입력하여 전송합니다.

    ```prompt
    Research current trends in AI-powered inventory forecasting for retail companies. Summarize the top three trends with supporting statistics.
    ```

    ```prompt
    소매업체의 AI 기반 재고 예측에 관한 최신 동향을 조사해 주세요. 주요 동향 세 가지를 뒷받침하는 통계와 함께 요약해 주세요.
    ```

    > **참고**: Researcher 에이전트가 조사를 시작하기 전에 기간, 지역, 우선적으로 확인할 통계 유형 등을 질문할 수 있습니다. 질문에 답하여 조사 범위를 구체화하거나, 다음 영문 또는 한국어 프롬프트 중 하나를 입력하여 에이전트가 적절히 판단해 진행하도록 합니다.

    ```prompt
    go ahead
    ```

    ```prompt
    적절히 판단해서 계속 진행해 주세요.
    ```

1. Researcher 에이전트가 반환한 체계적인 보고서와 인용 출처를 검토합니다.

1. 다음 영문 또는 한국어 후속 프롬프트 중 하나로 조사 범위를 좁힙니다.

    ```prompt
    Focus on trends that reduce stockouts and overstock costs.
    ```

    ```prompt
    품절과 과잉 재고 비용을 줄이는 동향에 초점을 맞춰 주세요.
    ```

1. 다음 영문 또는 한국어 프롬프트 중 하나로 문서에 넣을 내용을 준비하도록 요청합니다.

    ```prompt
    Summarize this into two sentences I can add to a customer case study.
    ```

    ```prompt
    고객 사례 연구에 추가할 수 있도록 이 내용을 두 문장으로 요약해 주세요.
    ```

1. 요약을 복사하여 **Northwind Case Study** Word 문서의 **성과(Results)** 섹션에 붙여 넣습니다. 그런 다음 Word의 Copilot에 다음 영문 또는 한국어 프롬프트 중 하나로 자연스럽게 통합하도록 요청합니다.

    ```prompt
    Integrate this research summary into the results section so it flows naturally with the rest of the paragraph.
    ```

    ```prompt
    이 조사 요약을 Results 섹션에 통합하여 문단의 나머지 내용과 자연스럽게 이어지도록 해 주세요.
    ```

1. 요약이 문단의 나머지 내용과 자연스럽게 통합되면 **완료**를 선택합니다.

## 작업 3: 사례 연구를 프레젠테이션으로 변환하기

경영진이 예정된 회의에서 사용할 짧은 사례 연구 프레젠테이션을 요청했습니다. 콘텐츠를 처음부터 다시 만드는 대신 PowerPoint의 Copilot으로 Word 문서에서 슬라이드를 생성합니다.

1. PowerPoint를 열고 새 빈 프레젠테이션을 만듭니다.

1. 메시지가 표시되면 테넌트 제공업체에서 제공한 자격 증명으로 로그인합니다.

1. PowerPoint 창 오른쪽 하단의 **Copilot** 아이콘을 선택하여 Copilot 창을 엽니다.

1. 메시지 입력란 위의 모드 드롭다운에서 **편집 허용(Allow editing)**을 선택합니다. 채팅으로만 응답하는 **채팅 전용(Chat only)** 모드와 달리 Copilot이 문서에 직접 변경 사항을 적용할 수 있습니다.

1. 슬래시(`/`)와 파일 이름을 입력하여 프롬프트에서 Word 문서를 참조합니다. 다음 영문 또는 한국어 프롬프트 중 하나를 사용합니다.

    ```prompt
    Create a presentation from /Northwind Case Study with slides for Introduction, Challenge, Solution, and Results.
    ```

    ```prompt
    /Northwind Case Study 문서를 바탕으로 Introduction, Challenge, Solution, Results 슬라이드를 포함하는 프레젠테이션을 만들어 주세요.
    ```

   > **참고**: Copilot이 프레젠테이션을 만들기 전에 원하는 슬라이드 수나 디자인 같은 세부 사항을 질문할 수 있습니다. 질문에 답하여 필요에 맞는 프레젠테이션을 만들도록 합니다.

1. 생성된 슬라이드를 검토합니다.

1. 다음 영문 또는 한국어 후속 프롬프트 중 하나로 콘텐츠를 다듬습니다.

    ```prompt
    Make the bullet points shorter and more action-oriented.
    ```

    ```prompt
    글머리 기호 항목을 더 짧고 행동 중심적인 표현으로 바꿔 주세요.
    ```

1. 슬라이드를 선택한 다음, 다음 영문 또는 한국어 프롬프트 중 하나로 Copilot에 내용을 뒷받침하는 이미지를 생성하도록 요청합니다.

    ```prompt
    Create an image representing a retailer using AI-powered analytics to manage inventory.
    ```

    ```prompt
    AI 기반 분석을 활용하여 재고를 관리하는 소매업체를 표현한 이미지를 만들어 주세요.
    ```

1. Copilot이 선택한 슬라이드에 추가한 이미지를 검토합니다. 필요하면 수정하거나 교체합니다.

1. 프레젠테이션을 **`Northwind Case Study - Overview`(Northwind 사례 연구 개요)**라는 이름으로 저장합니다.

## 작업 4: Outlook에서 진행 상황 공유하기

사례 연구와 프레젠테이션이 준비되었습니다. 이제 관리자에게 작업이 완료되었음을 알립니다.

1. Outlook을 열고 새 이메일 메시지를 만듭니다.

1. Copilot 아이콘을 선택하여 Copilot 창을 엽니다.

1. **+**(**원본 추가 및 관리(Add and manage sources)**) 단추를 선택하고 `Northwind Case Study` Word 문서와 `Northwind Case Study - Overview` 프레젠테이션을 찾아 선택합니다. 두 파일이 프롬프트 입력란 위에 표시되는지 확인합니다.

1. 다음 영문 또는 한국어 프롬프트 중 하나를 입력합니다.

    ```prompt
    Draft an email to my manager letting them know the Northwind Traders case study and presentation are complete and ready for review. Keep the tone professional and concise.
    ```

    ```prompt
    Northwind Traders 사례 연구와 프레젠테이션이 완료되어 검토할 준비가 되었음을 관리자에게 알리는 이메일 초안을 작성해 주세요. 전문적이고 간결한 어조를 사용해 주세요.
    ```

1. 초안을 검토하고 필요한 내용을 수정합니다.

1. 이메일 초안을 선택한 다음 표시되는 Copilot 아이콘을 선택합니다. Copilot 옵션에서 **코칭 받기(Get Coaching)**를 선택하여 어조와 명확성에 대한 제안을 검토합니다.

1. 메시지를 개선하는 데 도움이 되는 제안을 적용한 다음 최종 결과를 확인할 수 있도록 받는 사람을 자신으로 지정합니다.

1. **보내기(Send)**를 두 번 선택하여 이메일을 보냅니다.

## 요약

이 실습에서는 Word의 Copilot, Researcher 에이전트, PowerPoint, Outlook을 사용하여 빈 문서에서 고객에게 공유할 수 있는 사례 연구, 프레젠테이션, 진행 상황 공유 이메일까지 만들었습니다. 일상적으로 사용하는 Microsoft 365 앱을 벗어나지 않고 초안을 작성하고, 어조와 명확성을 다듬고, 외부 조사 내용을 반영하고, 앱 간에 콘텐츠 형식을 변환하고, 보내기 전에 글쓰기 코칭을 받는 과정을 연습했습니다.
