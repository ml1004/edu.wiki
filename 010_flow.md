Depth <- c( 0.34, 0.29, 0.28, 0.42, 0.29, 0.41, 0.76, 0.73, 0.46, 0.4)   
Flow  <- c( 0.636, 0.319, 0.734, 1.327, 0.487, 0.924, 7.35, 5.89, 1.979, 1.124)   

Depth <- rep(Depth, times = 10)    
Flow  <- rep(Flow, times = 10)   

df강의_유량비 <- data.frame(Depth, Flow)   

