The script below can be used to create the Win32 installer.

offview.nsi file contents:

	!include "MUI2.nsh"
	!include "FileAssociation.nsh"

	OutFile "offview-X.Y-win32-setup.exe"
	Name "OffView"
	CRCCheck on
	SetCompressor /SOLID lzma
	RequestExecutionLevel admin
	InstallDirRegKey HKLM "Software\OffView" "Install_Dir"
	InstallDir "$PROGRAMFILES\OffView"

	; Modern UI settings
	!define MUI_ICON "..\img\offview.ico"
	!define MUI_ABORTWARNING

	; Install pages
	!insertmacro MUI_PAGE_LICENSE "..\license.txt"
	!insertmacro MUI_PAGE_COMPONENTS
	!insertmacro MUI_PAGE_DIRECTORY
	!insertmacro MUI_PAGE_INSTFILES

	; Uninstall pages
	!insertmacro MUI_UNPAGE_CONFIRM
	!insertmacro MUI_UNPAGE_INSTFILES

	; Languages
	!insertmacro MUI_LANGUAGE "English"
	!insertmacro MUI_LANGUAGE "German"

	Section "OffView (required)" core
			SectionIn RO
			SetOutPath "$INSTDIR"
			File "..\release\offview.exe"
			File "readme.txt"
			File "..\license.txt"
			SetOutPath "$INSTDIR\doc"
			File "..\doc\help_en.html"
			File "..\doc\help_de.html"
			SetOutPath "$INSTDIR\doc\images"
			File "..\doc\images\*"
			WriteUninstaller "$INSTDIR\uninstaller.exe"
			WriteRegStr HKLM "Software\OffView" "Install_Dir" "$INSTDIR"
	SectionEnd

	Section "MingW Runtime" mingw
			SetOutPath "$INSTDIR"
			File "required_binaries\mingwm10.dll"
	SectionEnd

	Section "Qt Binaries" qt
			SetOutPath "$INSTDIR"
			File "required_binaries\QtCore4.dll"
			File "required_binaries\QtGui4.dll"
			File "required_binaries\QtOpenGL4.dll"
	SectionEnd

	Section "Example OFF Files" examples
			SetOutPath "$INSTDIR\examples"
			File "..\examples\cube.off"
			File "..\examples\red cube.off"
			File "..\examples\transparent cube.off"
			File "..\examples\vertex colored cube.off"
	SectionEnd

	Section "Start Menu Shortcuts" startmenu
			CreateDirectory "$SMPROGRAMS\OffView"
			CreateShortCut "$SMPROGRAMS\OffView\Remove OffView.lnk" "$INSTDIR\uninstaller.exe" "" "$INSTDIR\uninstaller.exe" 0
			CreateShortCut "$SMPROGRAMS\OffView\OffView.lnk" "$INSTDIR\offview.exe" "" "$INSTDIR\offview.exe" 0
			CreateShortCut "$SMPROGRAMS\OffView\readme.txt.lnk" "$INSTDIR\readme.txt" "" "$INSTDIR\readme.txt" 0
	SectionEnd

	Section "Desktop Shortcut" desktop
			CreateShortCut "$DESKTOP\OffView.lnk" "$INSTDIR\offview.exe" "" "$INSTDIR\offview.exe" 0
	SectionEnd

	Section "Register OFF files" register
			; Register file extension and flush the icon cache
			${registerExtension} "$INSTDIR\offview.exe" ".off" "ObjectFileFormat File"
			System::Call 'shell32.dll::SHChangeNotify(i, i, i, i) v (0x08000000, 0, 0, 0)'
	SectionEnd

	; English section descriptions
	LangString DESC_core ${LANG_ENGLISH} "OffView executable and help files."
	LangString DESC_mingw ${LANG_ENGLISH} "The MingW runtime is required to run OffView. If it's not already in your $$PATH, this component is required."
	LangString DESC_qt ${LANG_ENGLISH} "The Qt binaries are required to run OffView. If they are not already in your $$PATH, this component is required."
	LangString DESC_examples ${LANG_ENGLISH} "Some simple example OFF files."
	LangString DESC_startmenu ${LANG_ENGLISH} "Startmenu entry for OffView."
	LangString DESC_desktop ${LANG_ENGLISH} "Desktop shortcut for OffView."
	LangString DESC_register ${LANG_ENGLISH} "This will register all OFF files to open with OffView."

	; German section descriptions
	LangString DESC_core ${LANG_GERMAN} "Programm- und Hilfedateien von OffView."
	LangString DESC_mingw ${LANG_GERMAN} "Die MingW-Bibliothek wird von OffView benötigt. Wenn sie nicht im Suchpfad liegt, ist diese Komponente Pflicht!"
	LangString DESC_qt ${LANG_GERMAN} "Die Qt-Bibliothek wird von OffView benötigt. Wenn sie nicht im Suchpfad liegt, ist diese Komponente Pflicht!"
	LangString DESC_examples ${LANG_GERMAN} "Einige einfache OFF-Beispieldateien."
	LangString DESC_startmenu ${LANG_GERMAN} "Startmenüeintrag für OffView."
	LangString DESC_desktop ${LANG_GERMAN} "Desktopverknüpfung für OffView."
	LangString DESC_register ${LANG_GERMAN} "Alle OFF-Dateien mit OffView verknüpfen."

	; Insert section descriptions
	!insertmacro MUI_FUNCTION_DESCRIPTION_BEGIN
			!insertmacro MUI_DESCRIPTION_TEXT ${core} $(DESC_core)
			!insertmacro MUI_DESCRIPTION_TEXT ${mingw} $(DESC_mingw)
			!insertmacro MUI_DESCRIPTION_TEXT ${qt} $(DESC_qt)
			!insertmacro MUI_DESCRIPTION_TEXT ${examples} $(DESC_examples)
			!insertmacro MUI_DESCRIPTION_TEXT ${startmenu} $(DESC_startmenu)
			!insertmacro MUI_DESCRIPTION_TEXT ${desktop} $(DESC_desktop)
			!insertmacro MUI_DESCRIPTION_TEXT ${register} $(DESC_register)
	!insertmacro MUI_FUNCTION_DESCRIPTION_END

	Section "Uninstall"
			RMDir /r "$INSTDIR\examples"
			RMDir /r "$INSTDIR\doc"
			Delete "$INSTDIR\offview.exe"
			Delete "$INSTDIR\license.txt"
			Delete "$INSTDIR\readme.txt"
			Delete "$INSTDIR\uninstaller.exe"
			Delete "$INSTDIR\mingwm10.dll"
			Delete "$INSTDIR\QtCore4.dll"
			Delete "$INSTDIR\QtGui4.dll"
			Delete "$INSTDIR\QtOpenGL4.dll"
			RMDir "$INSTDIR"
			RMDir /r "$SMPROGRAMS\OffView"
			Delete "$DESKTOP\OffView.lnk"
			DeleteRegKey HKLM "Software\OffView"
			
			; Unregister file extension and flush the icon cache
			${unregisterExtension} ".off" "ObjectFileFormat File"
			System::Call 'shell32.dll::SHChangeNotify(i, i, i, i) v (0x08000000, 0, 0, 0)'
	SectionEnd

	Function .onInit
			; Language selection
			!insertmacro MUI_LANGDLL_DISPLAY
			
			; If the file mingwm10.dll in not in the search path,
			; the MingW Runtime is not optional!
			SearchPath $R4 "mingwm10.dll"
			StrCmp $R4 "" 0 got_mingw
					SectionSetFlags ${mingw} 17
					SectionSetText ${mingw} "MingW Runtime (required)"
			got_mingw:
			
			; If those three Qt-DLLs are not in the search path,
			; the Qt Binaries section is not optional!
			SearchPath $R4 "QtCore4.dll"
			StrCmp $R4 "" 0 done
					SectionSetFlags ${qt} 17
					SectionSetText ${qt} "Qt Binaries (required)"
					Goto done
			SearchPath $R4 "QtGui4.dll"
			StrCmp $R4 "" 0 done
					SectionSetFlags ${qt} 17
					SectionSetText ${qt} "Qt Binaries (required)"
					Goto done
			SearchPath $R4 "QtOpenGL4.dll"
			StrCmp $R4 "" 0 done
					SectionSetFlags ${qt} 17
					SectionSetText ${qt} "Qt Binaries (required)"
					Goto done
			done:
	FunctionEnd

	Function un.onInit      
			; Language selection
			!insertmacro MUI_LANGDLL_DISPLAY
	FunctionEnd

`FileAssociation.nsh` is available at http://nsis.sourceforge.net/File_Association

## Usage

1. Install NSIS from http://nsis.sourceforge.net/
1. Check out the tag of the newest version
1. Compile the source code with "qmake -config release offview.pro -Wall" and "make"
1. Create a "nsis" subfolder and place the scripts there
1. Create a "readme.txt" in the nsis directory
1. Create a "required_binaries" subdirectory in the nsis directory
1. Get the following MingW and Qt files and place them in "required_binaries": mingwm10.dll, QtCore4.dll, QtGui4.dll, QtOpenGL4.dll
1. Compile the offview.nsi with NSIS