SET(SOURCES screens/ui_MenuPage.c
    ui.c
    ui_helpers.c
    fonts/ui_font_FangZhengCuYuan20.c
    fonts/ui_font_SiYuanBold20.c
    fonts/ui_font_ALiDaKai20.c
    fonts/ui_font_iconfont30.c
    fonts/ui_font_iconfont25.c)

add_library(ui ${SOURCES})
