file(GLOB UI_SCREENS_SOURCES "${CMAKE_CURRENT_SOURCE_DIR}/screens/Src/*.c")
file(GLOB UI_IAMGES_SOURCES "${CMAKE_CURRENT_SOURCE_DIR}/images/*.c")
file(GLOB UI_FONTS_SOURCES   "${CMAKE_CURRENT_SOURCE_DIR}/fonts/*.c")
file(GLOB UTILS_SOURCES   "${CMAKE_CURRENT_SOURCE_DIR}/Utils/*.c")


set(SOURCES
    ui.c
    ui_helpers.c
    ${UI_SCREENS_SOURCES}
    ${UI_FONTS_SOURCES}
    ${UTILS_SOURCES}
    ${UI_IAMGES_SOURCES}
)

add_library(ui ${SOURCES})

# 头文件包含路径（screens/Inc 存放页面头文件）
target_include_directories(ui PUBLIC
    ${CMAKE_CURRENT_SOURCE_DIR}
    ${CMAKE_CURRENT_SOURCE_DIR}/screens/Inc
    ${CMAKE_CURRENT_SOURCE_DIR}/fonts/Inc
    ${CMAKE_CURRENT_SOURCE_DIR}/Utils
)
