* Avoid using forward declaration if can, e.g: issues with dynamic dispatch, template...
* Implementation's first including is preferred to be the header file
* Inline function should avoid virtual or recursive, also avoid functions with loop and switch
* Inline namespace is unless for versioning policy
* Avoid using namespace, using global class name instead 
* Use anonymous namespace in cc file when definitions are not referenced outside
* Grouping utilities functions under a namespace instead of creating a new class
* Pay attention for variable declared inside a loop, as there is penalty to call destruct or at each round
* Static and global variables should be trivial destructible, this avoids dealing with static initialization ordering, so avoid std:string as well as it is non trivial destructible, better with const char* const
* Static consts should be traced back with constexpr constructors, and a trivial destructor, if possible. If this cannot be done for some reason, then prefer a reference to a newly created pointer as global level (so it can never be deleted). 
* No virtual function call in constructor
* Constructor (except copy/move, or input of initializer_list) with single argument should be marked as explicit
* If copy or move assignment is present, a constructor should be declared 
* Avoid a public copy/move constructor or assignment operator for a base class to avoid chance of slicing. Provide a public virtual Clone method and a protected copy constructor instead
* Prefer struct to tuple/pair for more useful names
* For function parameters, prefer input parameteres before output, use const for reference types
using unique_ptr in function to pass ownership
* Declare nonexcept in move constructor may offer benefit when using in vector.resize(), and uses std::is_nothrow_move_constructible for conditional nonexcept
* Prefer using static_cast explicitly when converting type, also use arithmetic conversion like int64{x} if possible
* Prefer int rather than unsigned types
* Not to define macros in header file
* Prefer sizeof(varName) than sizeof(type)





