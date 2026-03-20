cmake_minimum_required(VERSION 3.10)

# Update the policy setting to avoid an error when loading the ament_cmake package
# at the current cmake version level
if(POLICY CMP0057)
    cmake_policy(SET CMP0057 NEW)
endif()

project(groot)

find_package(Qt6 COMPONENTS  Core Widgets Gui OpenGL Xml Svg SvgWidgets)
set(CMAKE_MODULE_PATH ${CMAKE_MODULE_PATH}  "${CMAKE_CURRENT_LIST_DIR}/cmake")

if(NOT CMAKE_VERSION VERSION_LESS 3.1)
    set(CMAKE_CXX_STANDARD 11)
    set(CMAKE_CXX_STANDARD_REQUIRED ON)
else()
    set(CMAKE_CXX_FLAGS "${CMAKE_CXX_FLAGS} -std=c++11")
endif()

#############################################################
find_package(ament_cmake QUIET)
find_package(catkin QUIET)

if(ament_cmake_FOUND)
  find_package(ament_index_cpp REQUIRED)
  find_package(behaviortree_cpp_v3 REQUIRED)

  set(dependencies
    behaviortree_cpp_v3
  )

  message(STATUS "---------------------")
  message(STATUS "Compiling with AMENT.")
  message(STATUS "---------------------")
elseif(catkin_FOUND OR CATKIN_DEVEL_PREFIX OR CATKIN_BUILD_BINARY_PACKAGE )
# http://answers.ros.org/question/230877/optionally-build-a-package-with-catkin/
  set(catkin_FOUND 1)
  # add_definitions( -DUSING_ROS )

  find_package(catkin REQUIRED COMPONENTS behaviortree_cpp_v3)

  message(STATUS "----------------------")
  message(STATUS "Compiling with CATKIN.")
  message(STATUS "----------------------")

  catkin_package(
    INCLUDE_DIRS 
    LIBRARIES qt_node_editor
    CATKIN_DEPENDS behaviortree_cpp_v3
    DEPENDS 
    )
endif()
#############################################################

set(CMAKE_INCLUDE_CURRENT_DIR ON)
set(CMAKE_POSITION_INDEPENDENT_CODE ON)
set(CMAKE_AUTOMOC ON)
set(CMAKE_AUTOUIC ON)
set(CMAKE_AUTORCC ON)

add_definitions(${Qt6Widgets_DEFINITIONS} -DNODE_EDITOR_STATIC )
set(CMAKE_CXX_FLAGS "${Qt6Widgets_EXECUTABLE_COMPILE_FLAGS}")

#set (CMAKE_CXX_FLAGS_DEBUG "${CMAKE_CXX_FLAGS_DEBUG} -fno-omit-frame-pointer -fsanitize=address")
#set (CMAKE_LINKER_FLAGS_DEBUG "${CMAKE_STATIC_LINKER_FLAGS_DEBUG} -fno-omit-frame-pointer -fsanitize=address")

if(ament_cmake_FOUND)
  INCLUDE_DIRECTORIES(include ./QtNodeEditor/include ./)
else()
  INCLUDE_DIRECTORIES(${catkin_INCLUDE_DIRS} ./QtNodeEditor/include ./  )
endif()

add_subdirectory( QtNodeEditor )

##########################################
# FIX ME in the future....

set(BUILD_EXAMPLES   OFF CACHE BOOL "")
set(BUILD_UNIT_TESTS OFF CACHE BOOL "")
set(BUILD_TOOLS OFF CACHE BOOL "")
set(BUILD_TESTING OFF CACHE BOOL "")
set(CATKIN_ENABLE_TESTING OFF CACHE BOOL "")

if(NOT catkin_FOUND AND NOT ament_cmake_FOUND)

    if(NOT EXISTS depend/BehaviorTree.CPP)
      message("Can't find the submodule BehaviorTree.CPP")
      message("Run [git submodule update --init --recursive]")
    endif()

    SET(BUILD_EXAMPLES OFF CACHE BOOL "Build tutorials and examples" FORCE)
    SET(BUILD_UNIT_TESTS OFF CACHE BOOL "Build the unit tests" FORCE)
    SET(BUILD_SHARED_LIBS OFF CACHE BOOL "Build shared libraries" FORCE)

    # look for BehaviorTree.CPP as submodule
    # use git submodule only if you are not compiling with catkin
    add_subdirectory( depend/BehaviorTree.CPP )
    include_directories( depend/BehaviorTree.CPP/include )

    message(STATUS "----------------------------------")
    message(STATUS "BehaviourTree.CPP submodule found.")
    message(STATUS "----------------------------------")
endif()

##########################################

set(APP_CPPS
    ./bt_editor/models/BehaviorTreeNodeModel.cpp
    ./bt_editor/models/SubtreeNodeModel.cpp

    ./bt_editor/mainwindow.cpp
    ./bt_editor/editor_flowscene.cpp
    ./bt_editor/utils.cpp
    ./bt_editor/bt_editor_base.cpp
    ./bt_editor/graphic_container.cpp
    ./bt_editor/startup_dialog.cpp

    ./bt_editor/sidepanel_editor.cpp
    ./bt_editor/sidepanel_replay.cpp
    ./bt_editor/custom_node_dialog.cpp

    ./bt_editor/XML_utilities.cpp
    )

set(RESOURCE_FILES
    ./bt_editor/resources/icons.qrc
    ./bt_editor/resources/style.qrc
    ./test_data/test_files.qrc
    )

set(FORMS_UI
  ./bt_editor/about_dialog.ui
  ./bt_editor/mainwindow.ui
  ./bt_editor/action_form.ui
  ./bt_editor/sidepanel_editor.ui
  ./bt_editor/sidepanel_replay.ui
  ./bt_editor/startup_dialog.ui
  ./bt_editor/custom_node_dialog.ui
  )

find_package(cppzmq CONFIG REQUIRED)

if( cppzmq_FOUND )
    message(STATUS "ZeroMQ found.")
    add_definitions( -DZMQ_FOUND )

    set(APP_CPPS ${APP_CPPS} ./bt_editor/sidepanel_monitor.cpp )
    set(FORMS_UI ${FORMS_UI} ./bt_editor/sidepanel_monitor.ui )

else()
    message(WARNING "ZeroMQ NOT found. Real-time monitoring disabled.")
endif()

QT6_WRAP_UI(FORMS_HEADERS ${FORMS_UI})

add_library(behavior_tree_editor STATIC
    ${APP_CPPS}
    ${FORMS_HEADERS}
)

SET(GROOT_DEPENDENCIES QtNodeEditor Qt6::Core Qt6::Widgets Qt6::Gui Qt6::OpenGL Qt6::Xml Qt6::Svg Qt6::SvgWidgets )

if(NOT WIN32)
    SET(GROOT_DEPENDENCIES ${GROOT_DEPENDENCIES} ncurses ncursesw tinfo )
endif()

if(ament_cmake_FOUND)
    ament_target_dependencies(behavior_tree_editor ${dependencies})
elseif( catkin_FOUND )
    SET(GROOT_DEPENDENCIES ${GROOT_DEPENDENCIES} ${catkin_LIBRARIES} )
else()
    SET(GROOT_DEPENDENCIES ${GROOT_DEPENDENCIES} behaviortree_cpp_v3 )
endif()

if( cppzmq_FOUND )
    if (APPLE)
        find_package(cppzmq)
        SET(GROOT_DEPENDENCIES ${GROOT_DEPENDENCIES} cppzmq cppzmq-static)
    else()
        SET(GROOT_DEPENDENCIES ${GROOT_DEPENDENCIES} cppzmq cppzmq-static)
    endif()
endif()

message("GROOT_DEPENDENCIES: ${GROOT_DEPENDENCIES}")
target_link_libraries(behavior_tree_editor ${GROOT_DEPENDENCIES} )


add_executable(Groot ./bt_editor/main.cpp  ${RESOURCE_FILES})
target_link_libraries(Groot behavior_tree_editor )

# Set up Qt plugin directory for Windows
if(WIN32)
    # Set Qt plugin paths
    if(DEFINED VCPKG_INSTALLED_DIR AND DEFINED VCPKG_TARGET_TRIPLET)
        SET(QT_PLUGINS_DIR "${VCPKG_INSTALLED_DIR}/${VCPKG_TARGET_TRIPLET}/Qt6/plugins")
        SET(QT_PLUGINS_DIR_DEBUG "${VCPKG_INSTALLED_DIR}/${VCPKG_TARGET_TRIPLET}/debug/Qt6/plugins")
        message(STATUS "QT_PLUGINS_DIR=${QT_PLUGINS_DIR}")
        message(STATUS "QT_PLUGINS_DIR_DEBUG=${QT_PLUGINS_DIR_DEBUG}")
        
        # Set Qt bin directory for runtime dependencies
        SET(QT_BIN_DIR "${VCPKG_INSTALLED_DIR}/${VCPKG_TARGET_TRIPLET}/bin")
        SET(QT_BIN_DIR_DEBUG "${VCPKG_INSTALLED_DIR}/${VCPKG_TARGET_TRIPLET}/debug/bin")
        message(STATUS "QT_BIN_DIR=${QT_BIN_DIR}")
        message(STATUS "QT_BIN_DIR_DEBUG=${QT_BIN_DIR_DEBUG}")
    endif()
    
    # Check if debug directories exist
    SET(USE_DEBUG_PATHS FALSE)
    IF(QT_PLUGINS_DIR_DEBUG)
        IF(EXISTS "${QT_PLUGINS_DIR_DEBUG}")
            SET(USE_DEBUG_PATHS TRUE)
        ENDIF()
    ENDIF()
    
    IF(USE_DEBUG_PATHS)
        # For vcpkg, use debug paths (which contain the 'd' suffixed DLLs)
        SET(QT_ENVIRONMENT "QT_PLUGIN_PATH=${QT_PLUGINS_DIR_DEBUG};${QT_PLUGINS_DIR}")
        SET(PATH_ENVIRONMENT "PATH=${QT_BIN_DIR_DEBUG};${QT_BIN_DIR};%PATH%")
        message(STATUS "Groot: Using Debug plugin paths")
    ELSE()
        SET(QT_ENVIRONMENT "QT_PLUGIN_PATH=${QT_PLUGINS_DIR}")
        SET(PATH_ENVIRONMENT "PATH=${QT_BIN_DIR};%PATH%")
        message(STATUS "Groot: Using Release plugin paths")
    ENDIF()
    
    # Combine all environment variables
    IF(USE_DEBUG_PATHS)
        SET(QT_PLATFORM_PLUGIN_PATH "QT_QPA_PLATFORM_PLUGIN_PATH=${QT_PLUGINS_DIR_DEBUG}/platforms")
    ELSE()
        SET(QT_PLATFORM_PLUGIN_PATH "QT_QPA_PLATFORM_PLUGIN_PATH=${QT_PLUGINS_DIR}/platforms")
    ENDIF()
    
    # For Visual Studio, use semicolons as separators and ensure proper escaping
    SET(DEBUGGER_ENVIRONMENT "PATH=${QT_BIN_DIR_DEBUG};${QT_BIN_DIR};%PATH%;QT_PLUGIN_PATH=${QT_PLUGINS_DIR_DEBUG};${QT_PLUGINS_DIR};${QT_PLATFORM_PLUGIN_PATH}")
    SET_PROPERTY(TARGET Groot PROPERTY VS_DEBUGGER_ENVIRONMENT "${DEBUGGER_ENVIRONMENT}")
    message(STATUS "Groot: VS_DEBUGGER_ENVIRONMENT=${DEBUGGER_ENVIRONMENT}")
    
    # Set Visual Studio debugger working directory to the build output directory
    set_property(TARGET Groot PROPERTY VS_DEBUGGER_WORKING_DIRECTORY "$<TARGET_FILE_DIR:Groot>")
    message(STATUS "Groot: Set VS_DEBUGGER_WORKING_DIRECTORY to $<TARGET_FILE_DIR:Groot>")
endif()

add_subdirectory(test)

######################################################
# INSTALL
if(ament_cmake_FOUND)
    set( GROOT_LIB_DESTINATION   lib )
    set( GROOT_INC_DESTINATION   include )
    set( GROOT_BIN_DESTINATION   lib/${PROJECT_NAME} )
elseif(catkin_FOUND)
    set( GROOT_LIB_DESTINATION   ${CATKIN_PACKAGE_LIB_DESTINATION} )
    set( GROOT_INC_DESTINATION   ${CATKIN_PACKAGE_INCLUDE_DESTINATION} )
    set( GROOT_BIN_DESTINATION   ${CATKIN_PACKAGE_BIN_DESTINATION} )
else()
    set( GROOT_LIB_DESTINATION   lib )
    set( GROOT_INC_DESTINATION   include )
    set( GROOT_BIN_DESTINATION   bin )
    
    INSTALL( FILES ${CMAKE_CURRENT_SOURCE_DIR}/groot_icon.png
			 DESTINATION share/icons/hicolor/256x256)
			 
	INSTALL( FILES ${CMAKE_CURRENT_SOURCE_DIR}/Groot.desktop
			 DESTINATION share/applications)
    
endif()

INSTALL(TARGETS behavior_tree_editor LIBRARY DESTINATION ${GROOT_LIB_DESTINATION} )
INSTALL(TARGETS Groot RUNTIME DESTINATION ${GROOT_BIN_DESTINATION} )

if(ament_cmake_FOUND)
  ament_export_include_directories(include)
  ament_export_dependencies(${GROOT_DEPENDENCIES} ${dependencies})
  ament_export_libraries(behavior_tree_editor)
  ament_package()
endif()
