# Limpeza_Windows
Arquivo Bat para limpeza de Windows

@echo off
cls
echo #########################################
echo #                                       #
echo #    LIMPEZA AVANÇADA DO WINDOWS        #
echo #      (Execute como Administrador)     #
echo #                                       #
echo #########################################
echo.
echo -----------------------------------------
echo [1/6] Limpando arquivos temporários...
del /q /f /s "%temp%\*.*"
del /q /f /s "C:\Windows\Temp\*.*"
echo Concluído!
echo -----------------------------------------
echo [2/6] Limpando cache DNS...
ipconfig /flushdns
echo Cache DNS limpo!
echo -----------------------------------------
echo [3/6] Limpando Lixeira...
rd /s /q %systemdrive%\$Recycle.bin
echo Lixeira limpa!
echo -----------------------------------------
echo [4/6] Limpando arquivos de pré-carregamento...
del /q /f /s "C:\Windows\Prefetch\*.*"
echo Pré-carregamento limpo!
echo -----------------------------------------
timeout /t 10
exit
