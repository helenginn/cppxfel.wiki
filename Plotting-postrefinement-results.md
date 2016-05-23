# Extract statistics from CrystFEL stream files
```awk
awk '/^Event/{ev=$2; sub("//", "", ev)} /^photon_energy/ {energy=$3} /^profile_radius/ {print ev " "energy" "$3}' input.stream |tee rlp-energy.dat
```
# Plotting in R
```r
crystfel <- read.table("rlp-energy.dat", header=F, col.names=c("Tag", "Energy", "RLP"))
params <- read.csv("test2-params_cycle_5.csv", header=T, skip=2)
crystfel$Filename <- paste0("img-",crystfel$Tag,"_0.mtz")

idx <- match(crystfel$Filename, params$Filename)
crystfel <- crystfel[!is.na(idx), ]
params <- params[idx[!is.na(idx)], ]

smoothScatter(12398/crystfel$Energy, params$Wavelength, 
              xlab="Beam Monitor (A)", ylab="cppxfel postrefinement (A)",
              main="Wavelength")
smoothScatter(12398/crystfel$RLP, params$rlpSize, 
              xlab="CrystFEL", ylab="cppxfel postrefinement",
              main="RLP size")

scale_color <- function(x, min_thresh=min(x, na.rm=TRUE), max_thresh=max(x, na.rm=TRUE)) {
  tmp <- ifelse(x > max_thresh, max_thresh, x)
  tmp <- ifelse(x < min_thresh, min_thresh, x)
  (tmp - min_thresh) / (max_thresh - min_thresh)
}

plot(12398/crystfel$Energy, params$Wavelength, 
     xlab="Beam Monitor (A)", ylab="cppxfel postrefinement (A)",
     main="Wavelength", pch=16, cex=0.5, col=grey(scale_color(params$Refcount)))

par(mfrow=c(2,2))
smoothScatter(params$Correl, params$Partcorrel, xlim=c(0, 1), ylim=c(0, 1))
smoothScatter(params$Refcount, params$Partcorrel, ylim=c(0, 1))
smoothScatter(params$Refcount, params$Correl, ylim=c(0, 1))
smoothScatter(params$rlpSize, params$Partcorrel, ylim=c(0, 1))

# partiality plot
par(mfrow=c(4, 1))
for (i in 0:3) {
  df <- read.csv(paste0("partiality_",i,".csv"), header=TRUE)
  plot(df$wavelength, df$percentage, type="l")
  lines(df$wavelength, df$partiality * 100, col=2)
}
```