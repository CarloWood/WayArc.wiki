# Initialization

WayArc uses several libraries that need to be initialized from main (using global variables in evil).
The first one is for debug output support:

```
int main()
{
  Debug(debug::init());
```


