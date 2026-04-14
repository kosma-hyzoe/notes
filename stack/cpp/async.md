```cpp
// Create a promise and its future ("wait for future result")
std::promise<std::string> myPromise;
std::future<std::string> myFuture = myPromise.get_future();

// Thread 1: Wait for the value (blocks here)
std::string result = myFuture.get(); // Waits until promise is set
std::cout << "Got: " << result << std::endl;

// Thread 2: Set the value
myPromise.set_value("Hello World"); // unblocks
```
