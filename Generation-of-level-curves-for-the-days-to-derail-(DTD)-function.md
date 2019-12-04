This page describes the current algorithm adopted by jsbrain to compute and visualize level curves of the days-to-derail (DTD) function which, for any point on the right side of the road, indicates how many days are left until the goal derails. Normally, this can be done in principle by simply stepping forward day-by-day along the PPR (pessimistic presumptive report) direction for that day until you reach the road. This is useful for figuring out the current safety buffer for the goal, starting from the latest datapoint. However, especially for goals with ybhp=true, regions for dtd <=1 (orange), dtd <=2 (blue), dtd <=7 (light green) and dtd>7 (dark green) need to be displayed, which requires a much more efficient, elegant and continuous algorithm to obtain the desired result. 

The idea for this algorithm comes from the observation that just like we can move forward along the PPR direction from any given point on the graph, we can also move backwards along the PPR for points on the road. Doing this would yield a mechanism for pre-computing the DTD value for every point on the graph. Naturally, this is not practical but gives us a way to at least visualise what the DTD field looks. In particular, we define the DTD function as follows:

DTD: R^2 -> R+

such that for any [t,v] in R^2, DTD([t,v]) yields days to derail as a positive real number
