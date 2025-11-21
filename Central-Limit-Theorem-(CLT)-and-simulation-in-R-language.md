Clear explaination can be found here: 
[Central Limit Theorem in Statistics](https://www.geeksforgeeks.org/maths/central-limit-theorem/)

One of the most basic principles in statistics, the Central Limit Theorem (CLT) describes how the sample mean distribution changes with increasing sample size.

>If the sample is sufficiently large (usually n > 30), then the sample means' distribution will be normally distributed regardless of the underlying population distribution, whether it is normal, skewed, or otherwise.  

![central limit theorem](https://media.geeksforgeeks.org/wp-content/uploads/20250704152400927981/central_limit_theorem.webp)

Here is a R snippet to simulate the CLT:

```R
CLT = function(x, color = "skyblue") {
  
  # 設定 2*2 的四格繪圖面板
  op <- par(mfrow=c(2,2))         
  
  # --- 1. 原始分佈 (n=1) ---
  hist(x, 
       nclass=50, 
       main="Original Distribution (n=1)",
       col=color) 
  
  # --- 2. 樣本量 n=2 的平均數 ---
  m2 <- matrix(x, nrow=2, )       
  xbar2 <- apply(m2, 2, mean)     
  hist(xbar2, 
       nclass=50, 
       main="Sample Mean Distribution (n=2)",
       col=color) 
  
  # --- 3. 樣本量 n=10 的平均數 ---
  m10 <- matrix(x, nrow=10, )     
  xbar10 <- apply(m10, 2, mean)   
  hist(xbar10, 
       nclass=50, 
       main="Sample Mean Distribution (n=10)",
       col=color) 
  
  # --- 4. 樣本量 n=20 的平均數 ---
  m20 <- matrix(x, nrow=20, )     
  xbar20 <- apply(m20, 2, mean)   
  hist(xbar20, 
       nclass=50, 
       main="Sample Mean Distribution (n=20)",
       col=color) 
  
  # 恢復原始的繪圖參數
  par(op) 
}

# --- 顏色列表 ---
colors_list <- c("tomato", "gold", "seagreen", "purple", 
                 "dodgerblue", "darkred", "orange", "grey")
# 設定種子以確保結果可重現
set.seed(42) 

# --- 1. 二項分佈 (Symmetric, Discrete) ---
# 參數: n=20, p=0.5
CLT(rbinom(100000, 20, 0.5), color = colors_list[1]) 

# --- 2. 均勻分佈 (Rectangular) ---
# 參數: a=0, b=1
CLT(runif(100000), color = colors_list[2]) 

# --- 3. 泊松分佈 (Asymmetric, Discrete) ---
# 參數: lambda=4
CLT(rpois(100000, 4), color = colors_list[3]) 

# --- 4. 幾何分佈 (Highly Asymmetric, Discrete) ---
# 參數: p=0.5
CLT(rgeom(100000, 0.5), color = colors_list[4]) 

# --- 5. 超幾何分佈 (Discrete) ---
# 參數: N=30, K=20, n=5 (桶中20個成功, 10個失敗, 抽取5次)
CLT(rhyper(100000, 20, 10, 5), color = colors_list[5]) 

# --- 6. 標準常態分佈 (Already Normal) ---
# 參數: mean=0, sd=1
CLT(rnorm(100000), color = colors_list[6]) 

# --- 7. 擲骰子分佈 (Discrete Uniform 1-6) ---
CLT(sample(1:6, 100000, replace=T), color = colors_list[7]) 

# --- 8. 丟銅板分佈 (Bernoulli 0 or 1) ---
CLT(sample(0:1, 100000, replace=T), color = colors_list[8])

```
You can [run](https://rdrr.io/snippets/) the snippet to see the output. 