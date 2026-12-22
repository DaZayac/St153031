set(SOURCES
    sort.cpp
)

add_library(${SORT_LIB} STATIC ${SOURCES})

target_include_directories(${SORT_LIB} PUBLIC ${CMAKE_CURRENT_SOURCE_DIR})

