## Production server
The production server can be accessed via SSH and is located at unburythelede.com.  Perform all monitoring and deploy tasks as deploy@unburythelede.com

## Useful commands
* watch -n 0.5 -d "ps aux | grep node"
** This command will monitor all node processes in real time.  Useful when deploying to see that the processes successfully stay up.