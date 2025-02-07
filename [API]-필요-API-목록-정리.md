### 주가지수
```
const stockIndexList = [
    {
        id: 1,
        label: "코스피",
        index_name: "KOSPI",
        country: "South Korea",
        curPrice: 2531.99,
        changeRate: -4.76,
    },
    {
        id: 2,
        label: "코스닥",
        index_name: "KOSDAQ",
        country: "South Korea",
        curPrice: 741.17,
        changeRate: -0.85,
    },
    {
        id: 3,
        label: "나스닥",
        index_name: "NASDAQ",
        country: "USA",
        curPrice: 19791.99,
        changeRate: +99.66,
    },
    {
        id: 4,
        label: "S&P 500",
        index_name: "SPX",
        country: "USA",
        curPrice: 6083.57,
        changeRate: +22.09,
    },
];

```

### 실시간 환율
```
const exchangeRates = {
    pkid: 141,
    count: 1,
    country: [
        {
            value: "1",
            subValue: "1 달러",
            currencyUnit: "달러",
        },
        {
            value: "1,447.80",
            subValue: "1,447.80 원",
            currencyUnit: "원",
        },
    ],
    calculatorMessage: "",
};
```

### 급상승, 급하락 종목 (실시간 차트)
```
// 주가 급등 (토스증권 실시간 차트 급상승)
const stockListTopIncr10 = [
    {
        id: 1,
        symbol: "어보브반도체",
        current_price: "12,930원",
        change_rate: "+2,980원 (29.9%)",
        daily_trading_value: "1,674억원",
        daily_trading_volume: "14,146,934주",
    },
    {
        id: 2,
        symbol: "CSA 코스믹",
        current_price: "1,089원",
        change_rate: "+251원 (29.9%)",
        daily_trading_value: "101억원",
        daily_trading_volume: "9,593,700주",
    },
    {
        id: 3,
        symbol: "아모센스",
        current_price: "6,690원",
        change_rate: "+1,540원 (29.9%)",
        daily_trading_value: "7.9억원",
        daily_trading_volume: "118,000주",
    },
    {
        id: 4,
        symbol: "전진건설로봇",
        current_price: "54,600원",
        change_rate: "+12,550원 (29.8%)",
        daily_trading_value: "3,193억원",
        daily_trading_volume: "6,506,086주",
    },
    {
        id: 5,
        symbol: "피아이이",
        current_price: "5,880원",
        change_rate: "+1,350원 (29.8%)",
        daily_trading_value: "1,178억원",
        daily_trading_volume: "21,755,624주",
    },
    {
        id: 6,
        symbol: "씨메스",
        current_price: "40,000원",
        change_rate: "+8,700원 (27.7%)",
        daily_trading_value: "1,396억원",
        daily_trading_volume: "3,960,966주",
    },
    {
        id: 7,
        symbol: "대동기어",
        current_price: "19,490원",
        change_rate: "+4,080원 (26.4%)",
        daily_trading_value: "2,401억원",
        daily_trading_volume: "13,347,670주",
    },
    {
        id: 8,
        symbol: "독시미티",
        current_price: "105,059원",
        change_rate: "+20,752원 (24.6%)",
        daily_trading_value: "2,443만원",
        daily_trading_volume: "232주",
    },
    {
        id: 9,
        symbol: "인스코비",
        current_price: "2,050원",
        change_rate: "+403원 (24.4%)",
        daily_trading_value: "286억원",
        daily_trading_volume: "14,534,006주",
    },
    {
        id: 10,
        symbol: "심텍",
        current_price: "14,410원",
        change_rate: "+2,790원 (24.0%)",
        daily_trading_value: "570억원",
        daily_trading_volume: "4,163,223주",
    },
];
// 주가 급락 (토스증권 실시간 차트 급하락)
const stockListTopDecr10 = [
    {
        id: 1,
        symbol: "셉터나",
        current_price: "11,591원",
        change_rate: "-8,971원 (43.6%)",
        daily_trading_value: "1,159,127원",
        daily_trading_volume: "100주",
    },
    {
        id: 2,
        symbol: "퍼스트 캐피탈",
        current_price: "28,942원",
        change_rate: "-19,521원 (40.2%)",
        daily_trading_value: "2,894,200원",
        daily_trading_volume: "100주",
    },
    {
        id: 3,
        symbol: "빌 홀딩스",
        current_price: "99,647원",
        change_rate: "-39,780원 (28.5%)",
        daily_trading_value: "5.1억원",
        daily_trading_volume: "5,173주",
    },
    {
        id: 4,
        symbol: "쿼드 그래픽스",
        current_price: "7,264원",
        change_rate: "-2,807원 (27.8%)",
        daily_trading_value: "7,235원",
        daily_trading_volume: "1주",
    },
    {
        id: 5,
        symbol: "엘프 뷰티",
        current_price: "93,699원",
        change_rate: "-34,354원 (26.8%)",
        daily_trading_value: "27억원",
        daily_trading_volume: "29,171주",
    },
    {
        id: 6,
        symbol: "상고마 테크놀로지스",
        current_price: "7,249원",
        change_rate: "-2,300원 (24.0%)",
        daily_trading_value: "7,235원",
        daily_trading_volume: "1주",
    },
    {
        id: 7,
        symbol: "사나라 메드테크",
        current_price: "39,071원",
        change_rate: "-12,155원 (23.7%)",
        daily_trading_value: "3,907,170원",
        daily_trading_volume: "100주",
    },
    {
        id: 8,
        symbol: "알파 테크놀로지 그룹",
        current_price: "18,826원",
        change_rate: "-5,708원 (23.2%)",
        daily_trading_value: "1,900,042원",
        daily_trading_volume: "101주",
    },
    {
        id: 9,
        symbol: "오니티 그룹",
        current_price: "45,019원",
        change_rate: "-11,952원 (20.9%)",
        daily_trading_value: "4,590,201원",
        daily_trading_volume: "102주",
    },
    {
        id: 10,
        symbol: "CVRX",
        current_price: "17,379원",
        change_rate: "-3,907원 (18.3%)",
        daily_trading_value: "17,365원",
        daily_trading_volume: "1주",
    },
];
```

### 주요 뉴스
```
const newsList = [
    {
        title: "[코스닥 마감] 美 고용지표 경계감 속 소폭 상승…대왕고래 관련주 ‘뚝’",
        time: "2시간 전",
        source: "이데일리",
        category: "증권",
        link: "*",
    },
    {
        title: "매출 10조 처음 넘긴 韓 인터넷기업은 네이버",
        time: "54분 전",
        source: "매일경제",
        category: "경제",
        link: "*",
    },
    {
        title: "테슬라, Model X 가격인상 발표",
        time: "1시간 전",
        source: "연합인포맥스",
        category: "자동차",
        link: "*",
    },
    {
        title: "엔화, G10 통화 중 ‘독보적 강세’···미일 정상회담 내용에 시장 촉각",
        time: "56분 전",
        source: "서울경제",
        category: "외환",
        link: "*",
    },
];
```