cmake_minimum_required (VERSION 4.3.0)

# 如果支持，请为 MSVC 编译器启用热重载。
if (POLICY CMP0141)
  cmake_policy(SET CMP0141 NEW)
  set(CMAKE_MSVC_DEBUG_INFORMATION_FORMAT "$<IF:$<AND:$<C_COMPILER_ID:MSVC>,$<CXX_COMPILER_ID:MSVC>>,$<$<CONFIG:Debug,RelWithDebInfo>:EditAndContinue>,$<$<CONFIG:Debug,RelWithDebInfo>:ProgramDatabase>>")
endif()

set(CMAKE_EXPERIMENTAL_CXX_IMPORT_STD "451f2fe2-a8a2-47c3-bc32-94786d8fc91b")
set(CMAKE_CXX_STANDARD_REQUIRED ON)
set(CMAKE_CXX_MODULE_STD ON)

project ("orchidStd")
project ("test_mylib")

add_executable (test_mylib "test/test.cpp")

add_library (orchidStd)
target_sources (orchidStd
	PUBLIC
		FILE_SET CXX_MODULES FILES
			"orchidStd.ixx"
			"std/stdCompat.ixx"
 "std/print.ixx")

target_compile_features (orchidStd PRIVATE cxx_std_23)
target_compile_features (test_mylib PRIVATE cxx_std_23)

find_package (fmt CONFIG REQUIRED)

target_link_libraries (orchidStd PRIVATE fmt::fmt)
target_link_libraries (test_mylib PRIVATE orchidStd)