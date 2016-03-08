# Rule of thumb
Use [Google C++ Style Guide](https://google.github.io/styleguide/cppguide.html) for most of the code.

This is working in progress, lots of things might get updated.


#Exceptions
##[Header Files](https://google.github.io/styleguide/cppguide.html#Header_Files)
####The #define Guard
Include `#pragma once`

##[Scoping](https://google.github.io/styleguide/cppguide.html#Scoping)
####Named Namespaces
Sometimes it's ok to use a _using-directive_ to make all names from a namespace available.
`using namespace foo`

##[Naming](https://google.github.io/styleguide/cppguide.html#Naming)
####Constant Names
Variables declared constexpr or const, **don't** have to start with _k_. Use **UPPER_CASE**


##[Formatting](https://google.github.io/styleguide/cppguide.html#Formatting)
####Spaces vs. Tabs
Default indent **4** spaces at a time.