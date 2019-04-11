Namespaces:
* Same as assigning a different endpoint/path
* Helps to minimize the number of TCP connections
* Can help separate between communication channels
* default namespace is '/' -> io.socket...
* set the namespace then it becomes namespace.on(...
* can broadcast to only that namespace or everyone in that one.
* Use redis to emit events from outside to inside.