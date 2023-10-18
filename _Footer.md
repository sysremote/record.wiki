# 总架构图

分为两套 ：
- 一种是直接pytorch2.0 + triton实现    优点是现成的架子（包括runtime），有可能是成功的，但是不支持多个框架，并且图优化是在pytorch2.0中
另外pytorch网络常常出现i1类型，需要考虑实际硬件支持情况

- 另一种是基于linalg 参考composable and modular code generation in mlir    优点是支持多种框架，支持triton输入， 分层明显，缺点是开发量较大，
技术要求也较高

https://github.com/dawxy/ACM-CODER/blob/master/%E3%80%90%E8%AE%BA%E6%96%87%26%26%E6%95%99%E7%A8%8B%E3%80%91/%E8%83%8C%E5%8C%85%E9%97%AE%E9%A2%98%E4%B9%9D%E8%AE%B2.pdf