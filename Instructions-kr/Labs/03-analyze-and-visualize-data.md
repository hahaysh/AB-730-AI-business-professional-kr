---
lab:
    title: 'Microsoft Copilot으로 데이터 분석 및 시각화하기'
    description: 'Excel의 Copilot과 Analyst 에이전트를 사용하여 판매 데이터의 동향을 파악하고, 피드백을 분석하고, 차트와 수식을 만듭니다.'
    duration: 20
    level: 100
    islab: true
    status: 'in-development'
    targetDate: '2027-03-01'
---

# Microsoft Copilot으로 데이터 분석 및 시각화하기

## 시나리오

이 실습에서는 Microsoft Copilot으로 분기별 판매 데이터를 분석합니다. Excel의 Copilot으로 동향을 파악하고, 고객 피드백을 분류하고, 차트를 생성합니다. 이어서 Analyst 에이전트로 같은 데이터를 더 깊이 분석하여 공유 가능한 보고서를 만듭니다.

이 실습을 마치면 다음 작업을 수행할 수 있습니다.

- Excel의 Copilot으로 데이터의 동향을 요약하고 차트를 생성합니다.
- Copilot으로 텍스트 열의 주제와 감정을 분석합니다.
- 수식을 직접 작성하는 대신 자연어로 만듭니다.
- Analyst 에이전트로 같은 데이터를 더 깊이 분석하여 공유 가능한 보고서를 만듭니다.

이 실습을 완료하는 데 약 **20분**이 소요됩니다.

> **팁**: 이 실습의 목적은 단계를 정확히 따라 하는 것보다 Excel의 Copilot 사용에 익숙해지는 데 있습니다. 예시를 그대로 입력하기보다 직접 만든 프롬프트를 사용해 봅니다. 자신의 데이터를 사용하고 싶다면 예시 프롬프트에서 이 실습의 열 이름(Region, Product, Quarter, UnitsSold, Revenue, CustomerFeedback)을 참조한다는 점에 유의합니다. 실제 데이터에 맞게 프롬프트를 수정해야 합니다.

## 시작하기 전에

다음 항목이 필요합니다.

- Microsoft 365 Copilot 라이선스가 있는 Microsoft 365 계정.
- `https://m365.cloud.microsoft.com`의 [Microsoft 365](https://m365.cloud.microsoft.com)를 통해 웹용 Excel에 액세스하거나 데스크톱 앱을 사용할 수 있는 환경.
- `https://copilot.cloud.microsoft`의 [Microsoft Copilot](https://copilot.cloud.microsoft)에 대한 액세스 권한.
- 이 실습의 샘플 데이터. `https://raw.githubusercontent.com/MicrosoftLearning/AB-730-AI-business-professional/main/Allfiles/quarterly-sales-data.csv`에서 [quarterly-sales-data.csv](https://raw.githubusercontent.com/MicrosoftLearning/AB-730-AI-business-professional/main/Allfiles/quarterly-sales-data.csv)를 다운로드합니다. Ctrl+S를 눌러 CSV 파일을 저장합니다.

1. Excel을 열고 새 빈 통합 문서를 만듭니다.

1. **데이터(Data)** 탭을 열고 **데이터 가져오기(Get Data)** > **데이터 가져오기...(Get Data...)** > **텍스트/CSV에서(From Text/CSV)**를 선택합니다. 이어서 **파일 업로드(Upload file)**를 선택하고 다운로드한 `quarterly-sales-data.csv` 파일을 선택하여 데이터를 가져옵니다.

1. **다음(Next)**을 선택합니다.

1. **파일 데이터 미리 보기(Preview file data)** 대화 상자에서 **파일 원본(File Origin)**, **구분 기호(Delimiter)**, **데이터 형식 검색(Data Type Detection)** 설정은 기본값으로 둡니다. **데이터 변환(Transform data)**을 선택하여 데이터를 새 워크시트의 표로 가져옵니다.

1. **Power Query 편집기(Power Query Editor)**를 닫고 **저장(Save)**을 선택하여 기본 Excel 창으로 돌아갑니다.

1. 통합 문서를 OneDrive에 **`Quarterly Sales Analysis`(분기별 판매 분석)**라는 이름으로 저장합니다.

1. 오른쪽 하단의 Copilot 아이콘을 선택하여 Copilot 창을 엽니다. 모드 드롭다운에서 **편집 허용(Allow editing)**을 선택하여 Copilot이 통합 문서에 직접 변경 사항을 적용할 수 있도록 합니다.

> **중요**: Excel의 Copilot은 OneDrive에 저장된 파일에서만 작동하며, 데이터는 표 또는 지원되는 범위 형식이어야 합니다. 이 실습을 진행하는 동안 **편집 허용**을 계속 선택해 둡니다. Copilot이 새 시트나 차트를 추가하도록 안내하는 대신 통합 문서에 직접 변경 사항을 적용합니다.

## 작업 1: Excel의 Copilot으로 동향 파악하기

관리자가 경영진 검토 회의에 앞서 지역별·제품별 판매 동향을 파악해 달라고 요청했습니다.

1. Copilot 창에 다음 영문 또는 한국어 프롬프트 중 하나를 입력합니다.

    ```prompt
    Summarize total revenue by region and highlight the top-performing region. Create a new worksheet and add the summary to it.
    ```

    ```prompt
    지역별 총매출을 요약하고 실적이 가장 좋은 지역을 강조해 주세요. 새 워크시트를 만들고 요약을 추가해 주세요.
    ```

1. Copilot이 생성한 요약을 검토합니다. 새 시트에 요약이 추가되었는지 확인합니다.

1. 분기별 판매 데이터가 있는 워크시트로 돌아갑니다. 데이터를 더 자세히 살펴보도록 Copilot 창에 다음 영문 또는 한국어 프롬프트 중 하나를 입력합니다.

    ```prompt
    Compare units sold between Q1 and Q2 for each product. Create a new worksheet and add the comparison to it.
    ```

    ```prompt
    제품별로 Q1과 Q2의 판매 수량을 비교해 주세요. 새 워크시트를 만들고 비교 내용을 추가해 주세요.
    ```

1. Copilot이 생성한 비교 내용을 검토합니다. Copilot이 새 시트에 제품별 비교를 추가합니다.

## 작업 2: 고객 피드백 분석하기

데이터에는 고객이 작성한 피드백 열이 있습니다. 각 의견을 하나씩 읽는 대신 Copilot에 반복되는 주제를 파악하도록 요청합니다.

1. 분기별 판매 데이터가 있는 워크시트로 돌아갑니다. Copilot 창에 다음 영문 또는 한국어 프롬프트 중 하나를 입력합니다.

    ```prompt
    Review the CustomerFeedback column and identify the major themes.
    ```

    ```prompt
    CustomerFeedback 열을 검토하고 주요 주제를 파악해 주세요.
    ```

1. 크기, 내구성, 배송 관련 의견 등 Copilot이 파악한 주제를 검토합니다. Copilot이 이 분석을 새 시트에 추가할 수도 있습니다.

1. 분기별 판매 데이터 워크시트를 선택한 다음, 다음 영문 또는 한국어 프롬프트 중 하나로 각 의견의 감정을 분류하도록 요청합니다.

    ```prompt
    Analyze the CustomerFeedback column and label each row by sentiment.
    ```

    ```prompt
    CustomerFeedback 열을 분석하고 각 행에 감정 분류 레이블을 지정해 주세요.
    ```

1. Copilot이 삽입한 새 분류 열을 검토합니다.

> **팁**: 주제가 너무 포괄적이라면 특정 제품이나 지역에 초점을 맞추도록 프롬프트를 수정합니다. 예를 들어 다음 영문 또는 한국어 프롬프트 중 하나를 사용합니다.

```prompt
Identify themes in feedback for the SummitPeak Backpack only.
```

```prompt
SummitPeak Backpack에 대한 피드백에서만 주제를 파악해 주세요.
```

## 작업 3: 차트 생성하기

경영진이 검토 회의에서 한눈에 파악할 수 있는 시각 자료를 요청했습니다.

1. Copilot 창에 다음 영문 또는 한국어 프롬프트 중 하나를 입력합니다.

    ```prompt
    Create a bar chart showing total revenue by region. Add it to a new worksheet.
    ```

    ```prompt
    지역별 총매출을 보여 주는 막대형 차트를 만들어 주세요. 새 워크시트에 추가해 주세요.
    ```

1. Copilot이 새 워크시트에 생성한 차트를 검토합니다.

1. 다음 영문 또는 한국어 후속 프롬프트 중 하나로 차트를 다듬습니다.

    ```prompt
    Add data labels and sort the regions from highest to lowest revenue.
    ```

    ```prompt
    데이터 레이블을 추가하고 매출이 높은 지역부터 낮은 지역 순으로 정렬해 주세요.
    ```

1. 수정된 차트를 검토합니다.

## 작업 4: Copilot으로 수식 만들기

직접 수식을 작성하지 않고 각 행의 판매 단위당 평균 매출을 계산합니다.

1. 데이터 옆의 빈 열을 선택한 다음 해당 열의 첫 번째 빈 셀을 선택합니다.

1. Copilot 창에 다음 영문 또는 한국어 프롬프트 중 하나를 입력합니다.

    ```prompt
    Calculate the average revenue per unit sold for each row using the Revenue and UnitsSold columns.
    ```

    ```prompt
    Revenue와 UnitsSold 열을 사용하여 각 행의 판매 단위당 평균 매출을 계산해 주세요.
    ```

1. 열을 검토합니다. **편집 허용**이 선택되어 있으므로 Copilot이 모든 행에 수식을 자동으로 추가합니다.

1. 마치면 **완료(Done)**를 선택합니다.

## 작업 5: Analyst 에이전트로 심층 보고서 생성하기

관리자는 간단한 요약을 넘어, 더 넓은 팀에 공유할 수 있는 동향과 권장 사항을 담은 완성도 높은 보고서도 요청했습니다.

1. `https://copilot.cloud.microsoft`에서 [Microsoft Copilot](https://copilot.cloud.microsoft)을 엽니다.

1. 왼쪽 탐색 창의 고정된 에이전트 목록에서 **애널리스트(Analyst)**를 선택합니다.

1. **+** 아이콘을 선택하고 OneDrive에 있는 `Quarterly Sales Analysis` Excel 통합 문서를 첨부합니다.

1. 다음 영문 또는 한국어 프롬프트 중 하나를 입력합니다.

    ```prompt
    Highlight key trends in revenue and units sold by region and product between Q1 and Q2. Identify any regions or products with declining revenue or units sold, or negative customer feedback themes. Include supporting charts or tables.
    ```

    ```prompt
    Q1과 Q2 사이의 지역별·제품별 매출과 판매 수량의 주요 동향을 강조해 주세요. 매출이나 판매 수량이 감소한 지역 또는 제품과 부정적인 고객 피드백 주제를 파악해 주세요. 이를 뒷받침하는 차트나 표를 포함해 주세요.
    ```

1. Analyst 에이전트가 생성한 보고서와 차트 또는 표를 검토합니다.

1. 다음 영문 또는 한국어 후속 프롬프트 중 하나로 분석을 구체화합니다.

    ```prompt
    Which product had the most negative customer feedback themes, and how does that align with its sales trend?
    ```

    ```prompt
    부정적인 고객 피드백 주제가 가장 많은 제품은 무엇이며, 해당 제품의 판매 동향과 어떤 관련이 있나요?
    ```

1. 다음 영문 또는 한국어 프롬프트 중 하나로 독자에 맞는 결과물을 준비하도록 요청합니다.

    ```prompt
    Summarize these findings into three bullet points for a leadership slide.
    ```

    ```prompt
    경영진용 슬라이드에 넣을 수 있도록 이 분석 결과를 글머리 기호 항목 세 개로 요약해 주세요.
    ```

## 요약

이 실습에서는 Excel의 Copilot으로 데이터를 탐색하고 시각화한 다음, Analyst 에이전트로 같은 데이터를 더 깊이 분석하여 공유 가능한 보고서를 만들었습니다. 수식을 처음부터 직접 작성하지 않고 동향 파악, 텍스트 기반 피드백 분석, 차트 생성 및 개선, 자연어를 통한 수식 작성, 독자에게 맞는 분석 결과 요약을 연습했습니다.
