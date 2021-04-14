# Year distributions

```
# Years - all 
Y <- read.csv("./YearNc.clu",header=FALSE,skip=2)$V1
t <- table(Y)
t 
length(t)
years <- as.numeric(names(t))
year <- years[153:304]
year
freq <- t[153:304]
plot(year,freq,cex=0.75,main="Publications per year")
yt <- c(0,100,500,1000,2000, 3000, 4000, 5000)
plot(year,freq,cex=1,main="Publications per year", yaxt="n", xlab = "Years", ylab = "Freq", pch=16)
axis(side=2,at=yt, labels=yt)


# Years - hits
Y <- read.csv("./YearDC1.clu",header=FALSE,skip=2)$V1
t <- table(Y)
t 
length(t)
years <- as.numeric(names(t))
year <- years[2:51]
year
freq <- t[2:51]
yt <- c(0,50,100,200,300, 400)
plot(year,freq,cex=1,main="Hits per year", yaxt="n", xlab = "Years", ylab = "Freq", pch=16)
axis(side=2,at=yt, labels=yt)

# Years - cited only 
Y <- read.csv("./YearDC0.clu",header=FALSE,skip=2)$V1
t <- table(Y)
t 
length(t)
years <- as.numeric(names(t))
year <- years[153:304]
year
freq <- t[153:304]
yt <- c(0,100,500,1000,2000, 3000, 4000, 5000)
plot(year,freq,cex=1,main="Cited only works per year", yaxt="n", xlab = "Years", ylab = "Freq", pch=16)
axis(side=2,at=yt, labels=yt)
```