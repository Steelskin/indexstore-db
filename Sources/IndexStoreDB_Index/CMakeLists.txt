add_library(Index STATIC
  FilePathIndex.cpp
  FileVisibilityChecker.cpp
  IndexDatastore.cpp
  indexstore_functions.def
  IndexStoreLibraryProvider.cpp
  IndexSystem.cpp
  StoreSymbolRecord.cpp
  SymbolIndex.cpp)
target_compile_options(Index PRIVATE
  -fblocks)
target_compile_definitions(Index PRIVATE LLVM_ENABLE_EXCEPTIONS=1)
if(MSVC)
  target_compile_options(Index PRIVATE /EHsc)
else()
  target_compile_options(Index PRIVATE -fexceptions)
endif()
target_include_directories(Index PUBLIC
  include)
target_link_libraries(Index PUBLIC
  Database
  Support)
target_link_libraries(Index PRIVATE
  Core)
if(NOT CMAKE_SYSTEM_NAME STREQUAL Darwin)
  target_link_libraries(Index PRIVATE
    dispatch)
endif()

if(NOT BUILD_SHARED_LIBS)
  set_property(GLOBAL APPEND PROPERTY IndexStoreDB_EXPORTS Index)
endif()