# What are Contracts?
Contracts are a way to monitor and test the integrity of your system at runtime. If used properly, they can reduce the time between the corruption of the systems state and a resulting error to a minimum or even catch the corruption. That makes it a lot easier to debug and maintain your system. 

# How do Contracts work?
Contracts are installed as [[Wrapper]] of CompiledMethods in the methodDict of a Class. Whenever the CompiledMethod would be executed, its Contract is executed instead.   
A Contract CAN test the input parameters, with which the method is called. When they do not match the type of input parameter under which the Method guarantees to work correctly, the Contract throws an Exception and stops. The test is defined in the `Precondition`.  
After that, the Contract tests, if the Object is in a proper state and is not defect. This is defined in the `Invariant` of the Objects class. An Object to fit the Invariant at all time. After guaranteeing a correct Objectstate and correct input parameters, the method is executed. After that, the Contract tests with a `Postcondition`, if the method executed properly and again tests if the Object still fits the Classes Invariant.

# When are Contracts executed?
A full Contract is ONLY executed on extern calls. If an Object calls itself, it has to know how to behave.

# How to use Contracts?
Contracts are managed via the [[ContracsBrowser]]. Yo