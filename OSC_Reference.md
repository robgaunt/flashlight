# Reference

### **OSC parameters**
**Current configuration:** Host 224.0.0.1, port (outgoing) 8888

### **OSC Endpoints**

**\[light \#\]/endpoint, values**  
\[light \#\] is 1, 2, 3, 4 or 'all'

**raw\_elevation:** Takes a value between 0 and 1\. This maps linearly to the \[minimum, maximum\] range of elevation defined by the bounds (see *set\_elevation\_upper\_bound* below).  
**raw\_azimuth:** Same as raw\_elevation, but controls rotation instead.  
**target\_grid:** Accepts two values between 0 and 1 representing an (x, y) point. Maps this to a position on the ground defined by some configuration settings, and aims searchlight at that position.  
**target\_grid\_elevation:** Used along with target\_grid to determine the z-coordinate to target.  
**draw\_grid:** Similar to target\_grid, but maps the point to an imaginary “screen” in the sky rather than a point on the ground.  
**draw\_grid\_yx:** Same as draw\_grid, but reverses the parameter order \- so it gets (y, x) instead of (x, y). This should be used in OSC controls, because the OSC grid control seems to send parameters in the opposite order you would expect.

**elevation\_limit:** lower limit for elevation  
**azimuth\_lower\_limit:** clockwise rotation limit  
**azimuth\_upper\_limit:** counter-clockwise rotation limit  
**limit\_reset:** resets all limits to 0 (no value)  
These endpoints accept a value between 0 and 1 representing the new bound value. They also move the searchlight to the position defined by the bound.  
A lower bound of 0 and an upper bound of 1 permits access to the full range of motion allowable by the motor controller.  
For example, suppose the full range of elevation supported by the controller is 0-90 degrees. *elevation\_limit* 0.25 restricts the range of elevation accessible by other OSC endpoints to minimum 22.5 degrees. So a value of 0 sent to *raw\_elevation* will set the elevation to 22.5 degrees.  
Values sent will be scaled to the limits.

**Debug tool for OSC Monitoring:** [https\://hexler.net/protokol](https://hexler.net/protokol) 
