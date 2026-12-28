# Reference

### **OSC parameters**
**Current configuration:** Host 224.0.0.1, port (outgoing) 8888

### **OSC Endpoints**

**\[light \#\]/endpoint, values**  
\[light \#\] is 1, 2, 3, 4 or 'all'

**raw\_elevation:** Takes a value between 0 and 1\. This maps linearly to the \[minimum, maximum\] range of elevation defined by the bounds (see *set\_elevation\_upper\_bound* below).  
**raw\_azimuth:** Takes a value between 0 and 1\. This maps linearly to the \[counter clockwise, clockwise\] range of azimuth defined by the bounds (see *set\_aziumth\_lower\_limit* and *set\_aziumth\_upper\_limit* below).  
**target\_grid:** Accepts two values between 0 and 1 representing an (x, y) point. Maps this to a position on the ground defined by some configuration settings, and aims searchlight at that position.  
**target\_grid\_elevation:** Used along with target\_grid to determine the z-coordinate to target.  
**draw\_grid:** Similar to target\_grid, but maps the point to an imaginary “screen” in the sky rather than a point on the ground.  
**draw\_grid\_yx:** Same as draw\_grid, but reverses the parameter order \- so it gets (y, x) instead of (x, y). This should be used in OSC controls, because the OSC grid control seems to send parameters in the opposite order you would expect.  
**raw\_elevation\_direct:** Takes a value between 0 and 1\. This value (unmapped) limited by \[minimum, maximum\] range of elevation defined by the bounds (see *set\_elevation\_upper\_bound* below).  
**raw\_azimuth\_direct180:** Takes a value between 0 and 1\. This maps linearly: 0 = counter-clockwise 90 degrees from center, 1 = clockwise 90 degrees from center, then limited to \[minimum, maximum\] range of azimuth defined by the bounds (see *set\_aziumth\_lower\_limit* and *set\_aziumth\_upper\_limit* below).  

**elevation\_limit:** lower limit for elevation  
**azimuth\_lower\_limit:** counter-clockwise rotation limit  
**azimuth\_upper\_limit:** clockwise rotation limit  
**limit\_reset:** resets all limits to 0 (no value)  
These endpoints accept a value between 0 and 1 representing the new bound value. They also move the searchlight to the position defined by the bound.  
A lower bound of 0 and an upper bound of 1 permits access to the full range of motion allowable by the motor controller.  
For example, suppose the full range of elevation supported by the controller is 0 (horizontal) to 90 (vertical) degrees. *elevation\_limit* 0.25 restricts the range of elevation accessible by other OSC endpoints to minimum 22.5 degrees. So a value of 0 sent to *raw\_elevation* will set the elevation to 22.5 degrees.  
Values sent will be scaled to the limits.  
**enable\_direct:** value of 1 enables *raw\_elevation\_direct* and *raw\_azimuth\_direct180* and disables other positioning endpoints, a value od 0 (default behavior) does the opposite.

**Debug tool for OSC Monitoring:** [https\://hexler.net/protokol](https://hexler.net/protokol) 
