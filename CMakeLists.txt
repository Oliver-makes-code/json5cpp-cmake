cmake_minimum_required(VERSION 3.31.1)
project(Json5CPP)

include(FetchContent)

set(JSONCPP_WITH_TESTS OFF)

FetchContent_Declare(
    jsoncpp_git
    GIT_REPOSITORY https://github.com/open-source-parsers/jsoncpp.git
    GIT_TAG ca98c98457b1163cca1f7d8db62827c115fec6d1
)

FetchContent_MakeAvailable(jsoncpp_git)

add_library(json5 INTERFACE)

target_include_directories(json5 INTERFACE json5cpp)

target_compile_features(json5 INTERFACE cxx_std_11)

target_link_libraries(json5 INTERFACE jsoncpp_static)
