option( PLUGIN_IO_QPHOTOSCAN "Install qPhotoscan I/O plugin" OFF )

if( PLUGIN_IO_QPHOTOSCAN )
	project( QPHOTOSCAN_IO_PLUGIN )

	AddPlugin( NAME ${PROJECT_NAME} TYPE io )

	add_subdirectory( include )
	add_subdirectory( src )

	set(QUAZIP_ENABLE_QTEXTCODEC OFF CACHE BOOL "Disable quazip text codec (not needed anymore)" FORCE)
	# CloudComPy: build the vendored quazip as a static library, embedded in the
	# plugin. Upstream quazip (>= 9e04f667) defaults to BUILD_SHARED_LIBS=ON,
	# which adds a runtime dependency on libquazip1-qt6.so / quazip1-qt6.dll
	# that is not part of the CloudComPy packages (wheels, conda, bundles).
	set(BUILD_SHARED_LIBS OFF)
	add_subdirectory( extern/quazip EXCLUDE_FROM_ALL )

	target_link_libraries( ${PROJECT_NAME} QuaZip::QuaZip )

endif()
