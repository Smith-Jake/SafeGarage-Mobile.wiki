# GetStatus
* ## Parameters
* * security_key:string
* ## Return Values
* * co:bool
* * smoke:bool
* * close_time:string format[HH:mm]
* * state:int
* * temp:int

# ToggleGarageDoor
* ## Parameters
* * security_key:string
* ## Return Values
* * success:bool
* * state:int
* * message:string

# SetCloseTime
* ## Parameters
* * security_key:string
* * close_time:string format[HH:mm]
* ## Return Values
* * success:bool
* * close_time:string format[HH:mm]