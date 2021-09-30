Trap 1:
std::is_assignable<int, int>::value is false
std::is_assignable<std::string, std::string>::value is true
std::is_assignable<int&, int>::value is true