project(boost)

set(boost_version "1.92.0")
set(BOOST_VERSION ${boost_version} PARENT_SCOPE)
set(boost_src "${CMAKE_CURRENT_SOURCE_DIR}")

add_library(boost_boost INTERFACE)
target_include_directories(boost_boost SYSTEM INTERFACE "${boost_src}")
target_compile_definitions(boost_boost INTERFACE
  "BOOST_NO_CXX98_FUNCTION_BASE=1"
  "BOOST_ALL_NO_LIB=1"
  "BOOST_ALL_STATIC_LINK=1"
  "BOOST_THREAD_DONT_PROVIDE_INTERRUPTIONS=1"
  "BOOST_PFR_USE_STD_MAKE_INTEGRAL_SEQUENCE=1"
  "BOOST_ASIO_NO_DEPRECATED=1"
)
