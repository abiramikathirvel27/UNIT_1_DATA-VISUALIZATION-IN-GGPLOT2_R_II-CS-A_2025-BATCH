# UNIT_1_DATA-VISUALIZATION-IN-GGPLOT2_R_II-CS-A_2025-BATCH
UNIT 1
ggplot(mpg,aes(x=displ,y=hwy))+geom_point()+geom_smooth(se=FALSE)
ggplot(mpg,aes(x=displ,y=hwy))+geom_point()+geom_smooth(aes(group=drv),se=FALSE)
ggplot(mpg,aes(x=displ,y=hwy,color=drv))+geom_point()+geom_smooth(se=FALSE)
ggplot(mpg,aes(x=displ,y=hwy))+geom_point(aes(color=drv))+geom_smooth(se=FALSE)
