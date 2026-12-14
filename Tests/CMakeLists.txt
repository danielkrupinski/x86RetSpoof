set(THREADS_PREFER_PTHREAD_FLAG ON)

find_package(Threads REQUIRED)

include(FetchContent)
FetchContent_Declare(
  googletest
  URL https://github.com/google/googletest/releases/download/v1.18.0/googletest-1.18.0.tar.gz
  URL_HASH SHA256=6e3191c1455468b3fc35a417fb565c1c5071aee1b7e7f85e30cf48a98d37d8b5
)

FetchContent_MakeAvailable(googletest)

add_executable(Tests FastcallTests.cpp ThiscallTests.cpp StdcallTests.cpp CdeclTests.cpp)
target_link_libraries(Tests gtest_main gmock Threads::Threads)

include(GoogleTest)
gtest_discover_tests(Tests)
