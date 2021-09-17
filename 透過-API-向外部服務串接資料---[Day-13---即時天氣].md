###### [Day 13 - 即時天氣] 建立一個即時天氣 App -  AAA A1 - 透過 API 向外部服務串接資料
```
- 在 React 中一定會使用到的 JavaScript 語法、JSX 的建立、條件渲染和迴圈在 JSX 中的使用、
談到了組件的拆分、把資料透過 props 帶入組件內部，並且使用了useState 這個 React Hooks。

- 透過 API 向外部服務串接資料

```

###### 定義並請求組件會使用到的資料 - useState 的更多使用 URL: 定義並請求組件會使用到的資料 - useState 的更多使用 - 需要的資料包括「城市名稱」、「天氣描述」、「當時溫度」、「風速」、「濕度」

###### 尋找合適的 API -

###### 定義組件中會用到的資料狀態 - useState - 找到 API 可以提供的資料後，我們要先來定義在 React 組件中會用到的資料，要定義 React 中資料狀態的方法就是使用 useState REF Day 06 - 計數器 - 醒醒啊！為什麼一動也不動 - useState 的使用。
```
實作的步驟如下：

1. 透過 import 從 react 套件中載入 useState

2. 透過之前學到的 useState(<預設值>) 來定義資料狀態

3. 將資料在透過 {} 代入 JSX 內

---
// ./src/WeatherApp.js

// STEP 1：載入 useState
import React, { useState } from 'react';
import styled from '@emotion/styled';

// ...

const WeatherApp = () => {
  // STEP 2：定義會使用到的資料狀態
  const [currentWeather, setCurrentWeather] = useState({
    observationTime: '2019-10-02 22:10:00',
    locationName: '臺北市',
    description: '多雲時晴',
    temperature: 27.5,
    windSpeed: 0.3,
    humid: 0.88,
  });

  // STEP 3：將資料帶入 JSX 中
  return (
    <Container>
      <WeatherCard>
        <Location>{currentWeather.locationName}</Location>
        <Description>
          {currentWeather.observationTime}
          {''}
          {currentWeather.description}
        </Description>
        <CurrentWeather>
          <Temperature>
            {currentWeather.temperature} <Celsius>°C</Celsius>
          </Temperature>
          <Cloudy />
        </CurrentWeather>
        <AirFlow>
          <AirFlowIcon />
          {currentWeather.windSpeed} m/h
        </AirFlow>
        <Rain>
          <RainIcon />
          {currentWeather.humid * 100} %
        </Rain>
        <Redo />
      </WeatherCard>
    </Container>
  );
};

export default WeatherApp;
```










###### WeatherApp.js
```
// STEP 1：載入 useEffect
import React, { useState, useEffect } from 'react';
import styled from '@emotion/styled';
// ...

const WeatherApp = () => {
  console.log('invoke function component');

  // useState ...

  // STEP 2：使用 useEffect Hook
  useEffect(() => {
    console.log('execute function in useEffect');
  });

  // handleClick ...

  return (
    <Container>
      {console.log('render')}
      <WeatherCard>
        {/* ... */}
      </WeatherCard>
    </Container>
  );
};

export default WeatherApp;
