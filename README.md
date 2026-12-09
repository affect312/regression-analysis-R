# RStudio 선형회귀분석 (Linear Regression) 핵심 정리

## Q1. RStudio에서 단순·다중 선형회귀 모델은 어떻게 적합하나요?
`lm()` 함수로 모델을 생성하고, `summary()` 함수로 회귀계수와 모델 적합도를 확인합니다.

```r
# 1. 단순 선형회귀 (종속변수 y ~ 독립변수 x1)
model_simple <- lm(y ~ x1, data = df)
summary(model_simple)

# 2. 다중 선형회귀 (독립변수 여러 개)
model_multi <- lm(y ~ x1 + x2 + x3, data = df)
summary(model_multi)

# 3. 교호작용(Interaction) 및 다항항 포함
model_inter <- lm(y ~ x1 * x2 + I(x1^2), data = df)
```

---

## Q2. `summary()` 결과표에서 어떤 지표를 우선 해석하나요?

| 출력 항목 | 의미 | 핵심 판단 기준 |
| :--- | :--- | :--- |
| **Estimate** | 회귀계수 ($\beta$) | 다른 변수가 고정일 때 해당 변수가 1단위 증가할 때의 $y$ 변화량 |
| **Pr(>\|t\|)** | 개별 변수의 p-value | 유의수준 **0.05 미만**이면 해당 독립변수가 통계적으로 유의함 |
| **Multiple R-squared** | 결정계수 ($R^2$) | 모델이 종속변수 분산을 설명하는 비율 (0~1) |
| **Adjusted R-squared** | 수정된 결정계수 | 변수 개수 증가에 따른 페널티를 반영한 설명력 (다중회귀 기준 지표) |
| **F-statistic (p-value)** | 모형 전체 유의성 | **0.05 미만**이면 회귀모형 전체가 통계적으로 유의함 |

---

## Q3. 회귀분석의 기본 가정과 다중공선성은 어떻게 검정하나요?

### 1) 잔차 진단 그래프 (시각적 확인)
```r
par(mfrow = c(2, 2))
plot(model_multi)
```
* **Residuals vs Fitted:** 잔차가 0을 중심으로 무작위 분포해야 함 (선형성·등분산성)
* **Normal Q-Q:** 점들이 대각선 직선 위에 놓여야 함 (정규성)
* **Scale-Location:** 추세선이 수평에 가까워야 함 (등분산성)
* **Residuals vs Leverage:** Cook's distance 점선 바깥의 이상치·영향점 확인

### 2) 통계적 가설검정 및 다중공선성(VIF)
```r
# 정규성 검정 (p > 0.05 이면 정규성 만족)
shapiro.test(residuals(model_multi))

# 등분산성 검정 (lmtest 패키지, p > 0.05 이면 등분산성 만족)
library(lmtest)
bptest(model_multi)

# 자기상관(독립성) 검정 (p > 0.05 또는 DW 통계량 2 근처면 양호)
dwtest(model_multi)

# 다중공선성 검정 (car 패키지, VIF 10 이상이면 다중공선성 의심)
library(car)
vif(model_multi)
```

---

## Q4. 범주형 변수 처리와 변수 선택은 어떻게 하나요?
* **범주형 변수:** `factor()`로 변환하면 R이 자동으로 더미 변수(Dummy Variable)를 생성하며, 기준 범주(Reference)는 `relevel()`로 변경합니다.
* **변수 선택:** AIC(Akaike Information Criterion)가 낮아지는 방향으로 `step()` 함수를 사용합니다.

```r
# 범주형 변수 기준값 변경
df$group <- relevel(factor(df$group), ref = "Control")

# 단계적 선택법 (Stepwise Selection)
model_step <- step(model_multi, direction = "both")
summary(model_step)
```

---

## Q5. 회귀분석 결과표와 그래프를 GitHub용으로 어떻게 내보내나요?
```r
# 1) 회귀계수 표를 깔끔한 데이터프레임/마크다운으로 변환 (broom, knitr 패키지)
library(broom)
library(knitr)
kable(tidy(model_multi), digits = 4)

# 2) 진단 그래프 이미지 저장
png("diagnostic_plots.png", width = 800, height = 800)
par(mfrow = c(2, 2))
plot(model_multi)
dev.off()
```
