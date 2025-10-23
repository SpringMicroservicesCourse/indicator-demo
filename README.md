# Spring Boot 健康檢查指標實戰 ⚡

[![Java](https://img.shields.io/badge/Java-21-orange.svg)](https://www.oracle.com/java/)
[![Spring Boot](https://img.shields.io/badge/Spring%20Boot-3.4.5-brightgreen.svg)](https://spring.io/projects/spring-boot)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

## 專案介紹

這是一個 Spring Boot 微服務架構實戰專案，專注於**健康檢查指標**的實作與監控。透過自定義 Health Indicator 和 Info Contributor，展示如何在生產環境中監控應用程式的運行狀況。

### 🎯 專案特色

- **自定義健康檢查**：實作 `CoffeeIndicator` 來監控咖啡庫存狀況
- **效能監控**：整合 `PerformanceInterceptor` 追蹤 API 響應時間
- **多種資料格式支援**：支援 JSON、Form Data、Multipart 等多種請求格式
- **快取機制**：整合 Spring Cache 提升查詢效能

> 💡 **為什麼選擇此專案？**
> - 學習 Spring Boot Actuator 的進階用法
> - 掌握微服務監控的最佳實踐
> - 了解如何自定義健康檢查邏輯
> - 實作生產環境的監控指標

## 技術棧

### 核心框架
- **Spring Boot 3.4.5** - 現代化 Java 應用程式框架
- **Spring Data JPA** - 物件關聯對應與資料存取
- **Spring Web MVC** - RESTful API 開發
- **Spring Boot Actuator** - 應用程式監控與管理

### 開發工具與輔助
- **H2 Database** - 內嵌式資料庫，適合開發測試
- **Joda Money** - 貨幣處理庫，確保金額計算精確性
- **Lombok** - 減少樣板程式碼，提升開發效率
- **Micrometer** - 應用程式指標收集與監控

## 專案結構

```
indicator-demo/
├── src/
│   ├── main/
│   │   ├── java/
│   │   │   └── tw/fengqing/spring/springbucks/waiter/
│   │   │       ├── controller/          # REST API 控制器
│   │   │       │   ├── CoffeeController.java
│   │   │       │   ├── CoffeeOrderController.java
│   │   │       │   └── PerformanceInteceptor.java
│   │   │       ├── model/               # 資料模型
│   │   │       │   ├── Coffee.java
│   │   │       │   ├── CoffeeOrder.java
│   │   │       │   └── MoneyConverter.java
│   │   │       ├── repository/          # 資料存取層
│   │   │       │   ├── CoffeeRepository.java
│   │   │       │   └── CoffeeOrderRepository.java
│   │   │       ├── service/             # 業務邏輯層
│   │   │       │   ├── CoffeeService.java
│   │   │       │   └── CoffeeOrderService.java
│   │   │       └── support/             # 支援元件
│   │   │           ├── CoffeeIndicator.java
│   │   │           └── CustomInfoContributor.java
│   │   └── resources/
│   │       ├── application.properties   # 應用程式設定
│   │       ├── schema.sql              # 資料庫結構
│   │       └── data.sql                # 初始資料
│   └── test/
├── pom.xml
└── README.md
```

## 快速開始

### 前置需求
- **Java 21** - 確保已安裝 JDK 21 或更新版本
- **Maven 3.6+** - 專案建置工具
- **IDE** - 建議使用 IntelliJ IDEA 或 Eclipse

### 安裝與執行

1. **克隆此倉庫：**
```bash
git clone https://github.com/SpringMicroservicesCourse/spring-microservices-course.git
cd indicator-demo
```

2. **編譯專案：**
```bash
mvn clean compile
```

3. **執行應用程式：**
```bash
mvn spring-boot:run
```

4. **驗證應用程式：**
```bash
# 檢查健康狀態
curl http://localhost:8080/actuator/health

# 查看應用程式資訊
curl http://localhost:8080/actuator/info

```

## 核心功能說明

### 🏥 健康檢查端點

#### 自定義健康檢查邏輯
```java
@Component
public class CoffeeIndicator implements HealthIndicator {
    @Autowired
    private CoffeeService coffeeService;

    @Override
    public Health health() {
        long count = coffeeService.getCoffeeCount();
        if (count > 0) {
            return Health.up()
                    .withDetail("count", count)
                    .withDetail("message", "We have enough coffee.")
                    .build();
        } else {
            return Health.down()
                    .withDetail("count", 0)
                    .withDetail("message", "We are out of coffee.")
                    .build();
        }
    }
}
```

**重要說明：**
- 當咖啡庫存大於 0 時，健康狀態為 `UP`
- 當咖啡庫存為 0 時，健康狀態為 `DOWN`
- 透過 `show-details=always` 設定顯示詳細資訊

#### 健康檢查端點
- **URL**: `http://localhost:8080/actuator/health`
- **功能**: 檢查應用程式整體健康狀況
- **回應格式**: JSON 格式的健康狀態資訊

**重要說明：**
- 提供應用程式的詳細資訊
- 包含作者、名稱、描述、版本等資訊
- 可根據需求自定義更多資訊

#### 資訊端點
- **URL**: `http://localhost:8080/actuator/info`
- **功能**: 顯示應用程式詳細資訊
- **回應格式**: JSON 格式的應用程式資訊

### ⚡ 效能監控

#### 效能攔截器
```java
@Slf4j
public class PerformanceInteceptor implements HandlerInterceptor {
    private ThreadLocal<StopWatch> stopWatch = new ThreadLocal<>();

    @Override
    public boolean preHandle(HttpServletRequest request, HttpServletResponse response, Object handler) {
        StopWatch sw = new StopWatch();
        stopWatch.set(sw);
        sw.start();
        return true;
    }

    @Override
    public void afterCompletion(HttpServletRequest request, HttpServletResponse response, Object handler, Exception ex) {
        StopWatch sw = stopWatch.get();
        sw.stop();
        // 記錄詳細的效能資訊
        log.info("{};{};{};{};{}ms;{}ms;{}ms", 
                request.getRequestURI(), method,
                response.getStatus(), ex == null ? "-" : ex.getClass().getSimpleName(),
                sw.getTotalTimeMillis(), sw.getTotalTimeMillis() - sw.getLastTaskTimeMillis(),
                sw.getLastTaskTimeMillis());
        stopWatch.remove();
    }
}
```

**重要說明：**
- 監控所有 `/coffee/**` 和 `/order/**` 路徑的請求
- 記錄請求處理時間、狀態碼、異常資訊
- 協助識別效能瓶頸和問題

## 進階說明

### 環境變數
```properties
# 資料庫設定
spring.datasource.url=jdbc:h2:mem:testdb
spring.datasource.driver-class-name=org.h2.Driver

# JPA 設定
spring.jpa.hibernate.ddl-auto=none
spring.jpa.show-sql=true

# Actuator 設定
management.endpoints.web.exposure.include=*
management.endpoint.health.show-details=always
# 確保 Info 端點顯示所有 info.* 屬性，這是 Spring Boot 3.x 的行為，在 Spring Boot 2.x 中不需要這個設定
management.info.env.enabled=true
```

### 設定檔說明
```properties
# application.properties 主要設定
# 資料庫相關
spring.jpa.hibernate.ddl-auto=none
spring.jpa.properties.hibernate.show_sql=true
spring.jpa.properties.hibernate.format_sql=true

# Actuator 監控端點
management.endpoints.web.exposure.include=*
management.endpoint.health.show-details=always
# 確保 Info 端點顯示所有 info.* 屬性，這是 Spring Boot 3.x 的行為，在 Spring Boot 2.x 中不需要這個設定
management.info.env.enabled=true

# 應用程式資訊
info.app.author=DigitalSonic
info.app.encoding=@project.build.sourceEncoding@
```

## API 端點說明

### 咖啡管理 API
- `GET /coffee/` - 取得所有咖啡列表
- `GET /coffee/{id}` - 根據 ID 取得咖啡資訊
- `GET /coffee/?name={name}` - 根據名稱取得咖啡資訊
- `POST /coffee/` - 新增咖啡（支援 JSON 和 Form Data）

### 訂單管理 API
- `GET /order/{id}` - 取得訂單資訊
- `POST /order/` - 建立新訂單

### 監控端點
- `GET /actuator/health` - 健康檢查
- `GET /actuator/info` - 應用程式資訊
- `GET /actuator/metrics` - 應用程式指標

## 參考資源

- [Spring Boot Actuator 官方文件](https://docs.spring.io/spring-boot/docs/current/reference/html/actuator.html)
- [Spring Boot Health Indicators](https://docs.spring.io/spring-boot/docs/current/reference/html/actuator.html#actuator.endpoints.health)
- [Micrometer 監控指標](https://micrometer.io/docs)

## 注意事項與最佳實踐

### ⚠️ 重要提醒

| 項目 | 說明 | 建議做法 |
|------|------|----------|
| 健康檢查邏輯 | 自定義健康檢查應考慮業務邏輯 | 根據實際業務需求設計檢查條件 |
| 效能監控 | API 響應時間監控 | 設定合理的效能閾值 |
| 資訊安全 | 生產環境中的端點暴露 | 限制敏感端點的存取權限 |

### 🔒 最佳實踐指南

- **健康檢查設計**：確保健康檢查邏輯反映真實的應用程式狀態
- **效能監控**：定期檢視效能日誌，識別效能瓶頸
- **資訊管理**：妥善管理應用程式資訊，避免暴露敏感資料
- **錯誤處理**：實作完善的錯誤處理機制，提升系統穩定性

## 授權說明

本專案採用 MIT 授權條款，詳見 LICENSE 檔案。

## 關於我們

我們主要專注在敏捷專案管理、物聯網（IoT）應用開發和領域驅動設計（DDD）。喜歡把先進技術和實務經驗結合，打造好用又靈活的軟體解決方案。

## 聯繫我們

- **FB 粉絲頁**：[風清雲談 | Facebook](https://www.facebook.com/profile.php?id=61576838896062)
- **LinkedIn**：[linkedin.com/in/chu-kuo-lung](https://www.linkedin.com/in/chu-kuo-lung)
- **YouTube 頻道**：[雲談風清 - YouTube](https://www.youtube.com/channel/UCXDqLTdCMiCJ1j8xGRfwEig)
- **風清雲談 部落格**：[風清雲談](https://blog.fengqing.tw/)
- **電子郵件**：[fengqing.tw@gmail.com](mailto:fengqing.tw@gmail.com)

---

**📅 最後更新：2025年7月31日**  