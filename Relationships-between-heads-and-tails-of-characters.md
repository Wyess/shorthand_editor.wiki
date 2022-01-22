head[0] = (x0, y0)  
tail[0] = head[0] + dp[0]

head[1] = tail[0] + pdp[1]  
tail[1] = head[1] + dp[1]  
…

head[n] = tail[n - 1] + pdp[n]  
tail[n] = head[n] + dp[n] = tail[n - 1] + pdp[n] + dp[n]  
