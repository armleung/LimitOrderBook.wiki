# Day 5 
Reach 1.3M transaction per second. \
Doing the comparison between the heap one and the AVL tree one [This Project](https://github.com/brprojects/Limit-Order-Book)\
From the result graph, you can see not only slower than the AVL tree one. \
But also the timing distribution are not quite close to one stable value. \
Result see follow\
![Heap Vs AVL Tree Timing Distribution](https://raw.githubusercontent.com/armleung/LimitOrderBook/refs/heads/main/analysis/2_CompareWithTree/AVLTreeVsHeap.png) 

# Day 3 & 4
Read this [blog](https://habr.com/en/articles/581170/) for benchmarking \
Quite useful, one point of the distribution of different type of order. 
For now, I will focus on Limit order only as different type order implement may invoke \
different data storage or even different flow. Might not be very relevant to current objective \ 
Let's foucs on Limit order and create some base benchmark first.

# Day 2
Got error when trying to using google benchmark in my MacPC.
`Unable to determine clock rate from sysctl: hw.cpufrequency` 
Since this project are focusing on doing comparison only for studying purpose. \
I think this is OK for use simple method (i.e. Google Test) as I always use same PC. 


# Day 1
Watched a video about [Design A Limit Order Book ](https://www.youtube.com/watch?v=nmYx6tQxtSs&t=943s)
I think this is a good starting point by implementing his idea first. 
Remark: Some comment in the video no one will implement like this in real world. Let's see...

# Day 0
I'm attempting to transition into the finance sector, \
but it's ironic that without prior experience, \
many employers won't consider you, regardless of your resume. \
I hope that completing side projects will improve my chances of landing an interview. \
Additionally, this approach is a valuable way to acquire domain-specific knowledge.