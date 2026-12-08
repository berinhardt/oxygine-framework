cmake_minimum_required (VERSION 3.16)

#OPTIONS
set(OX_HAVE_LIBJPEG 0)
set(OX_HAVE_LIBPNG 0)
set(OX_HAVE_LIBCURL 0)
set(OX_HAVE_HTTP 0)
set(OX_USE_SDL2 1)
option(OX_FORCE_HPC "Force half pixel correction as the default in ResAtlasPrebuilt" OFF)

#PACKAGES
find_package(OpenGL)
find_package(CURL)

#VARS
set(OXYGINE_ROOT ${CMAKE_CURRENT_SOURCE_DIR}/oxygine)
set(OXYGINE_SRC ${OXYGINE_ROOT}/src/oxygine)

set(FOLDERS oxygine oxygine/closure oxygine/minizip oxygine/core
			oxygine/core/gl oxygine/dev_tools oxygine/minizip
			oxygine/math oxygine/actor oxygine/tween oxygine/pugixml oxygine/json oxygine/res
			oxygine/text_utils oxygine/utils oxygine/winnie_alloc)


if (EMSCRIPTEN)
	set(PLATFORM emscripten)
	set(SOURCES ${OXYGINE_SRC}/core/emscripten/HttpRequestEmscriptenTask.cpp)
elseif (ANDROID)
	set(PLATFORM android)
	# Android compiles the folder set below. core/gl is not in it:
	# those six sources are named explicitly below. Android uses the Java HTTP
	# task, so core/curl must not be added to FOLDERS.
	set(FOLDERS oxygine/closure oxygine/core oxygine/math oxygine/actor
			oxygine/tween oxygine/pugixml oxygine/json oxygine/res
			oxygine/text_utils oxygine/dev_tools oxygine/utils
			oxygine/winnie_alloc oxygine/minizip oxygine)
elseif (IOS)
	# iOS compiles the folder set above and none of core/curl: its HTTP task is
	# core/ios/HttpRequestCocoaTask.mm, named below. PLATFORM=ios is what points
	# THIRD_PARTY at third_party/ios, where the image headers and archives are.
	set(PLATFORM ios)
else()
	set(FOLDERS ${FOLDERS} oxygine/core/curl)
	if (${CMAKE_SYSTEM_NAME} MATCHES "Linux") 	
		set(PLATFORM linux)
	elseif(${CMAKE_SYSTEM_NAME} MATCHES "Darwin")
		set(PLATFORM ios)
	elseif(MSVC)
		set(PLATFORM win32)
	elseif(MINGW)	
		set(PLATFORM win32_mingw)
	endif()
endif()

set(THIRD_PARTY ${OXYGINE_ROOT}/third_party/${PLATFORM})

# Explicit source lists, one per folder, in place of the glob this fork
# inherited. A file added under one of these folders has to be added here too,
# otherwise it is silently left out of the build; a listed path that does not
# exist fails the configure. Each list keeps the files the old pattern reached,
# including the headers it matched, so the target's inputs are unchanged.
set(OXYGINE_FOLDER_oxygine
	${OXYGINE_ROOT}/src/oxygine/AnimationFrame.cpp
	${OXYGINE_ROOT}/src/oxygine/AnimationFrame.h
	${OXYGINE_ROOT}/src/oxygine/AsyncTask.cpp
	${OXYGINE_ROOT}/src/oxygine/AsyncTask.h
	${OXYGINE_ROOT}/src/oxygine/Clock.cpp
	${OXYGINE_ROOT}/src/oxygine/Clock.h
	${OXYGINE_ROOT}/src/oxygine/Draggable.cpp
	${OXYGINE_ROOT}/src/oxygine/Draggable.h
	${OXYGINE_ROOT}/src/oxygine/Event.h
	${OXYGINE_ROOT}/src/oxygine/EventDispatcher.cpp
	${OXYGINE_ROOT}/src/oxygine/EventDispatcher.h
	${OXYGINE_ROOT}/src/oxygine/Font.cpp
	${OXYGINE_ROOT}/src/oxygine/Font.h
	${OXYGINE_ROOT}/src/oxygine/HttpRequestTask.cpp
	${OXYGINE_ROOT}/src/oxygine/HttpRequestTask.h
	${OXYGINE_ROOT}/src/oxygine/Image.cpp
	${OXYGINE_ROOT}/src/oxygine/Image.h
	${OXYGINE_ROOT}/src/oxygine/Input.cpp
	${OXYGINE_ROOT}/src/oxygine/Input.h
	${OXYGINE_ROOT}/src/oxygine/InputText.cpp
	${OXYGINE_ROOT}/src/oxygine/InputText.h
	${OXYGINE_ROOT}/src/oxygine/KeyEvent.h
	${OXYGINE_ROOT}/src/oxygine/MaskedRenderer.cpp
	${OXYGINE_ROOT}/src/oxygine/MaskedRenderer.h
	${OXYGINE_ROOT}/src/oxygine/Material.cpp
	${OXYGINE_ROOT}/src/oxygine/Material.h
	${OXYGINE_ROOT}/src/oxygine/MaterialCache.cpp
	${OXYGINE_ROOT}/src/oxygine/MaterialCache.h
	${OXYGINE_ROOT}/src/oxygine/PointerState.cpp
	${OXYGINE_ROOT}/src/oxygine/PointerState.h
	${OXYGINE_ROOT}/src/oxygine/PostProcess.cpp
	${OXYGINE_ROOT}/src/oxygine/PostProcess.h
	${OXYGINE_ROOT}/src/oxygine/Property.h
	${OXYGINE_ROOT}/src/oxygine/RenderDelegate.cpp
	${OXYGINE_ROOT}/src/oxygine/RenderDelegate.h
	${OXYGINE_ROOT}/src/oxygine/RenderState.h
	${OXYGINE_ROOT}/src/oxygine/STDRenderDelegate.cpp
	${OXYGINE_ROOT}/src/oxygine/STDRenderDelegate.h
	${OXYGINE_ROOT}/src/oxygine/STDRenderer.cpp
	${OXYGINE_ROOT}/src/oxygine/STDRenderer.h
	${OXYGINE_ROOT}/src/oxygine/Serializable.cpp
	${OXYGINE_ROOT}/src/oxygine/Serializable.h
	${OXYGINE_ROOT}/src/oxygine/Serialize.cpp
	${OXYGINE_ROOT}/src/oxygine/Serialize.h
	${OXYGINE_ROOT}/src/oxygine/TextStyle.h
	${OXYGINE_ROOT}/src/oxygine/ThreadLoader.cpp
	${OXYGINE_ROOT}/src/oxygine/ThreadLoader.h
	${OXYGINE_ROOT}/src/oxygine/TouchEvent.h
	${OXYGINE_ROOT}/src/oxygine/UpdateState.h
	${OXYGINE_ROOT}/src/oxygine/VisualStyle.cpp
	${OXYGINE_ROOT}/src/oxygine/VisualStyle.h
	${OXYGINE_ROOT}/src/oxygine/glm-config.h
	${OXYGINE_ROOT}/src/oxygine/initActor.h
	${OXYGINE_ROOT}/src/oxygine/key.cpp
	${OXYGINE_ROOT}/src/oxygine/key.h
	${OXYGINE_ROOT}/src/oxygine/oxygine-forwards.h
	${OXYGINE_ROOT}/src/oxygine/oxygine-include.h
)
set(OXYGINE_FOLDER_oxygine_closure
	${OXYGINE_ROOT}/src/oxygine/closure/closure.h
	${OXYGINE_ROOT}/src/oxygine/closure/closure_impl.h
)
set(OXYGINE_FOLDER_oxygine_minizip
	${OXYGINE_ROOT}/src/oxygine/minizip/ioapi.c
	${OXYGINE_ROOT}/src/oxygine/minizip/ioapi.h
	${OXYGINE_ROOT}/src/oxygine/minizip/ioapi_mem.c
	${OXYGINE_ROOT}/src/oxygine/minizip/ioapi_mem.h
	${OXYGINE_ROOT}/src/oxygine/minizip/unzip.c
	${OXYGINE_ROOT}/src/oxygine/minizip/unzip.h
)
set(OXYGINE_FOLDER_oxygine_core
	${OXYGINE_ROOT}/src/oxygine/core/FileSystem.cpp
	${OXYGINE_ROOT}/src/oxygine/core/FileSystem.h
	${OXYGINE_ROOT}/src/oxygine/core/ImageData.cpp
	${OXYGINE_ROOT}/src/oxygine/core/ImageData.h
	${OXYGINE_ROOT}/src/oxygine/core/ImageDataOperations.cpp
	${OXYGINE_ROOT}/src/oxygine/core/ImageDataOperations.h
	${OXYGINE_ROOT}/src/oxygine/core/Mutex.cpp
	${OXYGINE_ROOT}/src/oxygine/core/Mutex.h
	${OXYGINE_ROOT}/src/oxygine/core/NativeTexture.cpp
	${OXYGINE_ROOT}/src/oxygine/core/NativeTexture.h
	${OXYGINE_ROOT}/src/oxygine/core/Object.cpp
	${OXYGINE_ROOT}/src/oxygine/core/Object.h
	${OXYGINE_ROOT}/src/oxygine/core/Renderer.cpp
	${OXYGINE_ROOT}/src/oxygine/core/Renderer.h
	${OXYGINE_ROOT}/src/oxygine/core/Restorable.cpp
	${OXYGINE_ROOT}/src/oxygine/core/Restorable.h
	${OXYGINE_ROOT}/src/oxygine/core/STDFileSystem.cpp
	${OXYGINE_ROOT}/src/oxygine/core/STDFileSystem.h
	${OXYGINE_ROOT}/src/oxygine/core/ShaderProgram.h
	${OXYGINE_ROOT}/src/oxygine/core/Texture.cpp
	${OXYGINE_ROOT}/src/oxygine/core/Texture.h
	${OXYGINE_ROOT}/src/oxygine/core/ThreadDispatcher.cpp
	${OXYGINE_ROOT}/src/oxygine/core/ThreadDispatcher.h
	${OXYGINE_ROOT}/src/oxygine/core/ThreadMessages.h
	${OXYGINE_ROOT}/src/oxygine/core/UberShaderProgram.cpp
	${OXYGINE_ROOT}/src/oxygine/core/UberShaderProgram.h
	${OXYGINE_ROOT}/src/oxygine/core/VertexDeclaration.h
	${OXYGINE_ROOT}/src/oxygine/core/VideoDriver.cpp
	${OXYGINE_ROOT}/src/oxygine/core/VideoDriver.h
	${OXYGINE_ROOT}/src/oxygine/core/ZipFileSystem.cpp
	${OXYGINE_ROOT}/src/oxygine/core/ZipFileSystem.h
	${OXYGINE_ROOT}/src/oxygine/core/Zips.cpp
	${OXYGINE_ROOT}/src/oxygine/core/Zips.h
	${OXYGINE_ROOT}/src/oxygine/core/file.cpp
	${OXYGINE_ROOT}/src/oxygine/core/file.h
	${OXYGINE_ROOT}/src/oxygine/core/intrusive_ptr.h
	${OXYGINE_ROOT}/src/oxygine/core/log.cpp
	${OXYGINE_ROOT}/src/oxygine/core/log.h
	${OXYGINE_ROOT}/src/oxygine/core/ox_debug.h
	${OXYGINE_ROOT}/src/oxygine/core/oxygine.cpp
	${OXYGINE_ROOT}/src/oxygine/core/oxygine.h
	${OXYGINE_ROOT}/src/oxygine/core/pixel.h
	${OXYGINE_ROOT}/src/oxygine/core/ref_counter.h
	${OXYGINE_ROOT}/src/oxygine/core/system_data.cpp
	${OXYGINE_ROOT}/src/oxygine/core/system_data.h
	${OXYGINE_ROOT}/src/oxygine/core/vertex.h
)
set(OXYGINE_FOLDER_oxygine_core_gl
	${OXYGINE_ROOT}/src/oxygine/core/gl/NativeTextureGLES.cpp
	${OXYGINE_ROOT}/src/oxygine/core/gl/NativeTextureGLES.h
	${OXYGINE_ROOT}/src/oxygine/core/gl/ShaderProgramGL.cpp
	${OXYGINE_ROOT}/src/oxygine/core/gl/ShaderProgramGL.h
	${OXYGINE_ROOT}/src/oxygine/core/gl/VertexDeclarationGL.cpp
	${OXYGINE_ROOT}/src/oxygine/core/gl/VertexDeclarationGL.h
	${OXYGINE_ROOT}/src/oxygine/core/gl/VideoDriverGL.cpp
	${OXYGINE_ROOT}/src/oxygine/core/gl/VideoDriverGL.h
	${OXYGINE_ROOT}/src/oxygine/core/gl/VideoDriverGLES20.cpp
	${OXYGINE_ROOT}/src/oxygine/core/gl/VideoDriverGLES20.h
	${OXYGINE_ROOT}/src/oxygine/core/gl/oxgl.cpp
	${OXYGINE_ROOT}/src/oxygine/core/gl/oxgl.h
)
set(OXYGINE_FOLDER_oxygine_core_curl
	${OXYGINE_ROOT}/src/oxygine/core/curl/HttpRequestCurlTask.cpp
	${OXYGINE_ROOT}/src/oxygine/core/curl/HttpRequestCurlTask.h
)
set(OXYGINE_FOLDER_oxygine_dev_tools
	${OXYGINE_ROOT}/src/oxygine/dev_tools/DeveloperMenu.cpp
	${OXYGINE_ROOT}/src/oxygine/dev_tools/DeveloperMenu.h
	${OXYGINE_ROOT}/src/oxygine/dev_tools/TexturesInspector.cpp
	${OXYGINE_ROOT}/src/oxygine/dev_tools/TexturesInspector.h
	${OXYGINE_ROOT}/src/oxygine/dev_tools/TreeInspector.cpp
	${OXYGINE_ROOT}/src/oxygine/dev_tools/TreeInspector.h
	${OXYGINE_ROOT}/src/oxygine/dev_tools/TreeInspectorLine.cpp
	${OXYGINE_ROOT}/src/oxygine/dev_tools/TreeInspectorLine.h
	${OXYGINE_ROOT}/src/oxygine/dev_tools/TreeInspectorPage.cpp
	${OXYGINE_ROOT}/src/oxygine/dev_tools/TreeInspectorPage.h
	${OXYGINE_ROOT}/src/oxygine/dev_tools/TreeInspectorPreview.cpp
	${OXYGINE_ROOT}/src/oxygine/dev_tools/TreeInspectorPreview.h
)
set(OXYGINE_FOLDER_oxygine_math
	${OXYGINE_ROOT}/src/oxygine/math/AffineTransform.cpp
	${OXYGINE_ROOT}/src/oxygine/math/AffineTransform.h
	${OXYGINE_ROOT}/src/oxygine/math/Color.cpp
	${OXYGINE_ROOT}/src/oxygine/math/Color.h
	${OXYGINE_ROOT}/src/oxygine/math/Matrix.h
	${OXYGINE_ROOT}/src/oxygine/math/OBBox.h
	${OXYGINE_ROOT}/src/oxygine/math/Rect.h
	${OXYGINE_ROOT}/src/oxygine/math/ScalarMath.h
	${OXYGINE_ROOT}/src/oxygine/math/Vector2.h
	${OXYGINE_ROOT}/src/oxygine/math/Vector3.h
	${OXYGINE_ROOT}/src/oxygine/math/Vector4.h
)
set(OXYGINE_FOLDER_oxygine_actor
	${OXYGINE_ROOT}/src/oxygine/actor/Actor.cpp
	${OXYGINE_ROOT}/src/oxygine/actor/Actor.h
	${OXYGINE_ROOT}/src/oxygine/actor/Box9Sprite.cpp
	${OXYGINE_ROOT}/src/oxygine/actor/Box9Sprite.h
	${OXYGINE_ROOT}/src/oxygine/actor/Button.cpp
	${OXYGINE_ROOT}/src/oxygine/actor/Button.h
	${OXYGINE_ROOT}/src/oxygine/actor/ClipRectActor.cpp
	${OXYGINE_ROOT}/src/oxygine/actor/ClipRectActor.h
	${OXYGINE_ROOT}/src/oxygine/actor/ColorRectSprite.cpp
	${OXYGINE_ROOT}/src/oxygine/actor/ColorRectSprite.h
	${OXYGINE_ROOT}/src/oxygine/actor/DebugActor.cpp
	${OXYGINE_ROOT}/src/oxygine/actor/DebugActor.h
	${OXYGINE_ROOT}/src/oxygine/actor/MaskedSprite.cpp
	${OXYGINE_ROOT}/src/oxygine/actor/MaskedSprite.h
	${OXYGINE_ROOT}/src/oxygine/actor/Polygon.cpp
	${OXYGINE_ROOT}/src/oxygine/actor/Polygon.h
	${OXYGINE_ROOT}/src/oxygine/actor/ProgressBar.cpp
	${OXYGINE_ROOT}/src/oxygine/actor/ProgressBar.h
	${OXYGINE_ROOT}/src/oxygine/actor/SlidingActor.cpp
	${OXYGINE_ROOT}/src/oxygine/actor/SlidingActor.h
	${OXYGINE_ROOT}/src/oxygine/actor/Sprite.cpp
	${OXYGINE_ROOT}/src/oxygine/actor/Sprite.h
	${OXYGINE_ROOT}/src/oxygine/actor/Stage.cpp
	${OXYGINE_ROOT}/src/oxygine/actor/Stage.h
	${OXYGINE_ROOT}/src/oxygine/actor/TextField.cpp
	${OXYGINE_ROOT}/src/oxygine/actor/TextField.h
	${OXYGINE_ROOT}/src/oxygine/actor/WebImage.cpp
	${OXYGINE_ROOT}/src/oxygine/actor/WebImage.h
)
set(OXYGINE_FOLDER_oxygine_tween
	${OXYGINE_ROOT}/src/oxygine/tween/Tween.cpp
	${OXYGINE_ROOT}/src/oxygine/tween/Tween.h
	${OXYGINE_ROOT}/src/oxygine/tween/TweenAlphaFade.cpp
	${OXYGINE_ROOT}/src/oxygine/tween/TweenAlphaFade.h
	${OXYGINE_ROOT}/src/oxygine/tween/TweenAnim.cpp
	${OXYGINE_ROOT}/src/oxygine/tween/TweenAnim.h
	${OXYGINE_ROOT}/src/oxygine/tween/TweenGlow.cpp
	${OXYGINE_ROOT}/src/oxygine/tween/TweenGlow.h
	${OXYGINE_ROOT}/src/oxygine/tween/TweenOutline.cpp
	${OXYGINE_ROOT}/src/oxygine/tween/TweenOutline.h
	${OXYGINE_ROOT}/src/oxygine/tween/TweenQueue.cpp
	${OXYGINE_ROOT}/src/oxygine/tween/TweenQueue.h
)
set(OXYGINE_FOLDER_oxygine_pugixml
	${OXYGINE_ROOT}/src/oxygine/pugixml/pugixml.cpp
)
set(OXYGINE_FOLDER_oxygine_json
	${OXYGINE_ROOT}/src/oxygine/json/json-forwards.h
	${OXYGINE_ROOT}/src/oxygine/json/json.h
	${OXYGINE_ROOT}/src/oxygine/json/jsoncpp.cpp
)
set(OXYGINE_FOLDER_oxygine_res
	${OXYGINE_ROOT}/src/oxygine/res/CreateResourceContext.cpp
	${OXYGINE_ROOT}/src/oxygine/res/CreateResourceContext.h
	${OXYGINE_ROOT}/src/oxygine/res/ResAnim.cpp
	${OXYGINE_ROOT}/src/oxygine/res/ResAnim.h
	${OXYGINE_ROOT}/src/oxygine/res/ResAtlas.cpp
	${OXYGINE_ROOT}/src/oxygine/res/ResAtlas.h
	${OXYGINE_ROOT}/src/oxygine/res/ResAtlasGeneric.cpp
	${OXYGINE_ROOT}/src/oxygine/res/ResAtlasGeneric.h
	${OXYGINE_ROOT}/src/oxygine/res/ResAtlasPrebuilt.cpp
	${OXYGINE_ROOT}/src/oxygine/res/ResAtlasPrebuilt.h
	${OXYGINE_ROOT}/src/oxygine/res/ResBuffer.cpp
	${OXYGINE_ROOT}/src/oxygine/res/ResBuffer.h
	${OXYGINE_ROOT}/src/oxygine/res/ResFont.cpp
	${OXYGINE_ROOT}/src/oxygine/res/ResFont.h
	${OXYGINE_ROOT}/src/oxygine/res/ResFontBM.cpp
	${OXYGINE_ROOT}/src/oxygine/res/ResFontBM.h
	${OXYGINE_ROOT}/src/oxygine/res/ResStarlingAtlas.cpp
	${OXYGINE_ROOT}/src/oxygine/res/ResStarlingAtlas.h
	${OXYGINE_ROOT}/src/oxygine/res/Resource.cpp
	${OXYGINE_ROOT}/src/oxygine/res/Resource.h
	${OXYGINE_ROOT}/src/oxygine/res/Resources.cpp
	${OXYGINE_ROOT}/src/oxygine/res/Resources.h
	${OXYGINE_ROOT}/src/oxygine/res/SingleResAnim.cpp
	${OXYGINE_ROOT}/src/oxygine/res/SingleResAnim.h
)
set(OXYGINE_FOLDER_oxygine_text_utils
	${OXYGINE_ROOT}/src/oxygine/text_utils/Aligner.cpp
	${OXYGINE_ROOT}/src/oxygine/text_utils/Aligner.h
	${OXYGINE_ROOT}/src/oxygine/text_utils/Node.cpp
	${OXYGINE_ROOT}/src/oxygine/text_utils/Node.h
	${OXYGINE_ROOT}/src/oxygine/text_utils/TextBuilder.cpp
	${OXYGINE_ROOT}/src/oxygine/text_utils/TextBuilder.h
)
set(OXYGINE_FOLDER_oxygine_utils
	${OXYGINE_ROOT}/src/oxygine/utils/AtlasBuilder.cpp
	${OXYGINE_ROOT}/src/oxygine/utils/AtlasBuilder.h
	${OXYGINE_ROOT}/src/oxygine/utils/ImageUtils.cpp
	${OXYGINE_ROOT}/src/oxygine/utils/ImageUtils.h
	${OXYGINE_ROOT}/src/oxygine/utils/cdecode.c
	${OXYGINE_ROOT}/src/oxygine/utils/cdecode.h
	${OXYGINE_ROOT}/src/oxygine/utils/intrusive_list.h
	${OXYGINE_ROOT}/src/oxygine/utils/stringUtils.cpp
	${OXYGINE_ROOT}/src/oxygine/utils/stringUtils.h
)
set(OXYGINE_FOLDER_oxygine_winnie_alloc
	${OXYGINE_ROOT}/src/oxygine/winnie_alloc/system_alloc.cpp
	${OXYGINE_ROOT}/src/oxygine/winnie_alloc/system_alloc.h
	${OXYGINE_ROOT}/src/oxygine/winnie_alloc/winnie_alloc.cpp
	${OXYGINE_ROOT}/src/oxygine/winnie_alloc/winnie_alloc.h
	${OXYGINE_ROOT}/src/oxygine/winnie_alloc/winnie_alloc_config.h
)

foreach(ITEM ${FOLDERS})
	string(REPLACE / _ FOLDER ${ITEM})
	if (NOT DEFINED OXYGINE_FOLDER_${FOLDER})
		message(FATAL_ERROR
			"No explicit source list for folder '${ITEM}' (expected OXYGINE_FOLDER_${FOLDER})")
	endif()
	set(FLS ${OXYGINE_FOLDER_${FOLDER}})
	set(SOURCES ${SOURCES} ${FLS})
	string(REPLACE / \\ SGROUP ${ITEM})
	source_group(${SGROUP} FILES ${FLS})
endforeach(ITEM)

if (ANDROID)
	# The JNI sources and the core/gl set, which FOLDERS does not cover.
	set(SOURCES ${SOURCES}
		${OXYGINE_SRC}/core/android/jniUtils.cpp
		${OXYGINE_SRC}/core/android/jniHelper.cpp
		${OXYGINE_SRC}/core/android/HttpRequestJavaTask.cpp
		${OXYGINE_SRC}/core/gl/NativeTextureGLES.cpp
		${OXYGINE_SRC}/core/gl/oxgl.cpp
		${OXYGINE_SRC}/core/gl/VertexDeclarationGL.cpp
		${OXYGINE_SRC}/core/gl/ShaderProgramGL.cpp
		${OXYGINE_SRC}/core/gl/VideoDriverGL.cpp
		${OXYGINE_SRC}/core/gl/VideoDriverGLES20.cpp)
endif()

if (IOS)
	# The Objective-C++ glue the folder globs do not reach. ios.mm is the SDL
	# platform integration; HttpRequestCocoaTask.mm is the platform's HTTP task
	# and supplies HttpRequestTask::init()/release(), which is why OX_HAVE_HTTP
	# is set for iOS below.
	set(SOURCES ${SOURCES}
		${OXYGINE_SRC}/core/ios/ios.mm
		${OXYGINE_SRC}/core/ios/HttpRequestCocoaTask.mm)
endif()

add_library(oxygine-framework STATIC ${SOURCES})

if (ANDROID)
	set(OXYGINE_ANDROID_LIBS ${THIRD_PARTY}/libraries/${ANDROID_ABI})
	foreach(LIB png jpeg)
		if (NOT EXISTS ${OXYGINE_ANDROID_LIBS}/lib${LIB}.a)
			message(FATAL_ERROR
				"Missing prebuilt lib${LIB} for ${ANDROID_ABI}: ${OXYGINE_ANDROID_LIBS}/lib${LIB}.a")
		endif()
	endforeach()

	# Create the imported targets this branch links below. png and jpeg are
	# prebuilt per-ABI archives; the existence loop above has already failed the
	# configure, naming the archive and the ABI, if one is missing.
	add_library(png STATIC IMPORTED)
	set_target_properties(png PROPERTIES IMPORTED_LOCATION ${OXYGINE_ANDROID_LIBS}/libpng.a)
	add_library(jpeg STATIC IMPORTED)
	set_target_properties(jpeg PROPERTIES IMPORTED_LOCATION ${OXYGINE_ANDROID_LIBS}/libjpeg.a)
	# `png` and `jpeg` are in this module's PUBLIC link interface, so the
	# archive each name refers to has to be resolvable from a consumer outside
	# this directory (the Android entry point, and the iOS shell link generator,
	# which reads the target graph from the root). Imported targets are
	# directory-scoped unless made GLOBAL.
	set_property(TARGET png PROPERTY IMPORTED_GLOBAL TRUE)
	set_property(TARGET jpeg PROPERTY IMPORTED_GLOBAL TRUE)

	# png and jpeg belong to this module: its sources include png.h and
	# jpeglib.h and call into both. They are named here, by the module whose own
	# sources reference them, PUBLIC because a static target's link dependency
	# reaches its consumers whether it is written PUBLIC or PRIVATE, and
	# selectively rather than whole. The header directories still come from
	# third_party/android/libpng and /libjpeg below.
	target_link_libraries(oxygine-framework PUBLIC GLESv2 log)
endif()

if (IOS)
	# The prebuilt image archives that ship beside the third_party/ios header
	# trees. The Xcode project links them by file name; here they are imported
	# targets so the OX_HAVE_LIBPNG/LIBJPEG blocks below can keep naming `png`
	# and `jpeg` the way the other platforms do.
	set(OXYGINE_IOS_LIBS ${THIRD_PARTY}/libraries)
	# libpng.a carries no platform load command and links against both SDKs.
	# libjpeg.a carries LC_VERSION_MIN_IPHONEOS, which the simulator linker
	# rejects ("building for 'iOS-simulator', but linking in object file ...
	# built for 'iOS'"), so the simulator build links the IOSSIMULATOR-tagged
	# libjpeg-simulator.a shipped beside it (ios-app-interaction#19).
	# CMAKE_OSX_SYSROOT resolves to the SDK path (`.../iPhoneSimulator<v>.sdk`),
	# so compare lowercased.
	string(TOLOWER "${CMAKE_OSX_SYSROOT}" OXYGINE_OSX_SYSROOT_LOWER)
	set(OXYGINE_IOS_JPEG ${OXYGINE_IOS_LIBS}/libjpeg.a)
	if (OXYGINE_OSX_SYSROOT_LOWER MATCHES "simulator")
		set(OXYGINE_IOS_JPEG ${OXYGINE_IOS_LIBS}/libjpeg-simulator.a)
	endif()
	foreach(LIB png)
		if (NOT EXISTS ${OXYGINE_IOS_LIBS}/lib${LIB}.a)
			message(FATAL_ERROR
				"Missing prebuilt lib${LIB} for iOS: ${OXYGINE_IOS_LIBS}/lib${LIB}.a")
		endif()
	endforeach()
	if (NOT EXISTS ${OXYGINE_IOS_JPEG})
		message(FATAL_ERROR
			"Missing prebuilt libjpeg for iOS: ${OXYGINE_IOS_JPEG}")
	endif()
	add_library(png STATIC IMPORTED)
	set_target_properties(png PROPERTIES IMPORTED_LOCATION ${OXYGINE_IOS_LIBS}/libpng.a)
	add_library(jpeg STATIC IMPORTED)
	set_target_properties(jpeg PROPERTIES IMPORTED_LOCATION ${OXYGINE_IOS_JPEG})
	# `png` and `jpeg` are in this module's PUBLIC link interface, so the
	# archive each name refers to has to be resolvable from a consumer outside
	# this directory (the iOS shell link generator, which reads the target graph
	# from the root). Imported targets are directory-scoped unless made GLOBAL.
	set_property(TARGET png PROPERTY IMPORTED_GLOBAL TRUE)
	set_property(TARGET jpeg PROPERTY IMPORTED_GLOBAL TRUE)
endif()

target_link_libraries(oxygine-framework PUBLIC glm)

target_include_directories(oxygine-framework PRIVATE ${OXYGINE_SRC})
target_include_directories(oxygine-framework PUBLIC ${OXYGINE_ROOT}/src)
if (EMSCRIPTEN)
	# SDL headers come from emcc's -sUSE_SDL=2 port, declared below; this
	# branch deliberately adds no in-tree SDL include directory.
elseif (WIN32)	
	#hardcoded path to SDL2 on windows
	target_include_directories(oxygine-framework PUBLIC ${CMAKE_CURRENT_SOURCE_DIR}/../SDL/include)
elseif (IOS)
	# iOS builds against the in-tree SDL submodule, the same tree the Xcode
	# project's $(SDL)/include points at.
	target_include_directories(oxygine-framework PUBLIC ${CMAKE_CURRENT_SOURCE_DIR}/../SDL/include)
elseif (ANDROID)
	# Android builds against the in-tree SDL submodule, so this does not
	# depend on find_path locating a system SDL2.
	target_include_directories(oxygine-framework PUBLIC ${CMAKE_CURRENT_SOURCE_DIR}/../SDL/include)
	# The framework headers include glm through '<module>/../glm', the spelling
	# clang records. The PUBLIC glm target below exports the collapsed absolute
	# path, so put this spelling first; it only affects this target's own
	# compile.
	target_include_directories(oxygine-framework BEFORE PRIVATE
		"${CMAKE_CURRENT_SOURCE_DIR}/../glm")
else(WIN32)
	find_path(SDL2_INCLUDE_DIRS NAMES SDL2/SDL.h)

	if (SDL2_INCLUDE_DIRS)		
		target_include_directories(oxygine-framework PUBLIC ${SDL2_INCLUDE_DIRS}/SDL2)
	else()
		target_include_directories(oxygine-framework PUBLIC ${CMAKE_CURRENT_SOURCE_DIR}/../SDL/include)
	endif()
endif(EMSCRIPTEN)

if (EMSCRIPTEN)
	set(OX_HAVE_LIBPNG 1)
	set(OX_HAVE_LIBJPEG 1)
	set(OX_HAVE_HTTP 1)
	set(OX_USE_SDL2 1)

	# The one JS library this fork ships; the examples link it through
	# em_link_pre_js.
	set(OXYGINE_JS_LIBRARIES ${OXYGINE_SRC}/core/emscripten/main.js)

	# The emscripten port settings this library needs. A port setting on the
	# compile line makes emcc install that port's headers into the sysroot, so
	# every port whose headers oxygine sources include (SDL.h, png.h, jpeglib.h)
	# has to be requested while compiling; otherwise a fresh sysroot fails the
	# compile before anything links. The link line keeps its own copy so linking
	# never depends on a sysroot some earlier compile happened to populate.
	# USE_WEBGL2 only selects the link-time GL binding, so it stays link-only.
	target_compile_options(oxygine-framework PUBLIC -sUSE_SDL=2)
	target_link_options(oxygine-framework PUBLIC -sUSE_SDL=2)
	target_compile_options(oxygine-framework PUBLIC -sUSE_LIBPNG=1)
	target_link_options(oxygine-framework PUBLIC -sUSE_LIBPNG=1)
	target_compile_options(oxygine-framework PUBLIC -sUSE_LIBJPEG=1)
	target_link_options(oxygine-framework PUBLIC -sUSE_LIBJPEG=1)
	target_link_options(oxygine-framework PUBLIC -sUSE_WEBGL2=1)
elseif (${CMAKE_SYSTEM_NAME} MATCHES "Linux") 		
	set(OX_HAVE_LIBJPEG 1)
	set(OX_HAVE_LIBPNG 1)
	if (CURL_FOUND)
		target_include_directories(oxygine-framework PUBLIC ${CURL_INCLUDE_DIRS})
		target_link_libraries(oxygine-framework PUBLIC ${CURL_LIBRARIES})
	endif()
	target_link_libraries(oxygine-framework PUBLIC ${OPENGL_LIBRARIES})
elseif (IOS)
	# What the oxygine_ios target sets: OX_HAVE_LIBPNG and OX_HAVE_LIBJPEG in
	# GCC_PREPROCESSOR_DEFINITIONS, and -DFORCE_HPC with -DNDEBUG in
	# OTHER_CFLAGS. NDEBUG is already unconditional above; -DFORCE_HPC is the
	# OX_FORCE_HPC option, which the project turns on for every target, so the
	# option is forced here to keep a standalone configure of this directory
	# matching the project.
	set(OX_HAVE_LIBJPEG 1)
	set(OX_HAVE_LIBPNG 1)
	set(OX_FORCE_HPC ON)
	# OX_HAVE_HTTP is set because the Xcode project simply never defines
	# OX_NO_HTTP: HttpRequestCocoaTask.mm owns HttpRequestTask::init()/release()
	# and the null bodies in HttpRequestTask.cpp, compiled under OX_NO_HTTP,
	# would collide with them.
	set(OX_HAVE_HTTP 1)
elseif(MSVC)
	set(OX_HAVE_LIBJPEG 1)
	set(OX_HAVE_LIBPNG 1)
	set(OX_HAVE_LIBCURL 1)
	set(OX_HAVE_HTTP 1)

	set(libprefix lib)

	set(OX_DEFINITIONS	${OX_DEFINITIONS} -D_CRT_SECURE_NO_WARNINGS)
elseif(MINGW)	
	set(libprefix lib)

	set(OX_HAVE_LIBPNG 1)
	set(OX_HAVE_LIBCURL 1)
	set(OX_HAVE_HTTP 1)

	target_include_directories(oxygine-framework PUBLIC ${THIRD_PARTY}/curl/)
elseif (ANDROID)
	# The png/jpeg backends are used, and the 32-bit file API keeps minizip on
	# the same off_t as the rest of the build. The OX_HAVE_LIBPNG/LIBJPEG blocks
	# below add their own -D flags and the third_party/android include dirs; the
	# archives those headers belong to are linked by this module in its Android
	# branch above.
	set(OX_HAVE_LIBJPEG 1)
	set(OX_HAVE_LIBPNG 1)
	# OX_NO_HTTP must not be defined: the Java task supplies init() and
	# release(), which the null bodies compiled under OX_NO_HTTP would collide
	# with.
	set(OX_HAVE_HTTP 1)
	set(OX_DEFINITIONS	${OX_DEFINITIONS} -DUSE_FILE32API)
endif()

if (OX_HAVE_LIBCURL)	
	set(OX_DEFINITIONS ${OX_DEFINITIONS} -DOX_HAVE_LIBCURL)
endif(OX_HAVE_LIBCURL)



# NDEBUG is read by the framework itself (oxygine-include.h, oxygine.cpp) and
# propagates to consumers via the PUBLIC target_compile_definitions below.
set(OX_DEFINITIONS ${OX_DEFINITIONS} -DNDEBUG)

# FORCE_HPC sets the half pixel correction default in ResAtlasPrebuilt.h.
if (OX_FORCE_HPC)
	set(OX_DEFINITIONS ${OX_DEFINITIONS} -DFORCE_HPC)
endif(OX_FORCE_HPC)

if (NOT OX_HAVE_HTTP)
	set(OX_DEFINITIONS ${OX_DEFINITIONS} -DOX_NO_HTTP)
endif(NOT OX_HAVE_HTTP)

if (EMSCRIPTEN)
	set(OX_DEFINITIONS ${OX_DEFINITIONS} -DOX_NO_MT)
endif(EMSCRIPTEN)



if (MINGW)
	target_include_directories(oxygine-framework PUBLIC ${THIRD_PARTY}/zlib)
elseif (ANDROID)
	# third_party/android has no pthreads directory, so only zlib is added.
	target_include_directories(oxygine-framework PUBLIC ${THIRD_PARTY}/zlib)
elseif (IOS)
	# third_party/ios carries only the image header trees and their archives;
	# pthreads and zlib come from the SDK, as they do in the Xcode project,
	# which lists neither under HEADER_SEARCH_PATHS.
else()
	target_include_directories(oxygine-framework PUBLIC ${THIRD_PARTY}/pthreads/include/ ${THIRD_PARTY}/zlib)
endif()		

if (FORCE_GLES)
	target_link_libraries(oxygine-framework PUBLIC libGLESv2.lib)
endif(FORCE_GLES)

if (OX_USE_SDL2)
	if (ANDROID)
		# android.mk's framework module declares no shared libraries; the main module
		# provides SDL2. Linking it here — PUBLIC or PRIVATE — still puts it on every
		# consumer's link line for a static library, so the framework must not name it.
		# The SDL include directories below stay PUBLIC, and OX_USE_SDL2 stays 1.
	else()
		target_link_libraries(oxygine-framework PUBLIC SDL2)
		if (NOT EMSCRIPTEN)
			target_link_libraries(oxygine-framework PUBLIC SDL2main)
		endif()
	endif()
endif(OX_USE_SDL2)


if (MINGW) 
	target_link_libraries(oxygine-framework PUBLIC mingw32 pthread psapi libcurl_imp ws2_32)

elseif (WIN32)
	target_link_libraries(oxygine-framework PUBLIC 
		pthreadVCE2
		libcurl_imp
		ws2_32)

elseif(EMSCRIPTEN)
elseif(ANDROID)
	# Android supplies pthread through libc; there is nothing to link.
else()
	target_link_libraries(oxygine-framework PUBLIC pthread)
endif()

if (OX_HAVE_LIBPNG)
	set(OX_DEFINITIONS	${OX_DEFINITIONS} -DOX_HAVE_LIBPNG=1)

	if (NOT EMSCRIPTEN)
		# clang records the include directory text in the DWARF line table.
		# Android's image include directories carry a doubled slash, which CMake
		# collapses in an include directory, so they are INTERFACE for consumers
		# and a raw -I for this target's own compile, which CMake passes through
		# verbatim.
		if (ANDROID)
			target_include_directories(oxygine-framework INTERFACE ${THIRD_PARTY}//libpng)
			target_compile_options(oxygine-framework PRIVATE "-I${THIRD_PARTY}//libpng")
		else()
			target_include_directories(oxygine-framework PUBLIC ${THIRD_PARTY}/libpng)
		endif()
		# The archive is named once for every platform that uses it: the
		# imported target created in the ANDROID branch above, or a plain -lpng
		# name elsewhere. The doubled-slash INTERFACE directory above stays: it
		# is this target's own spelling, matched by the raw -I on its compile.
		target_link_libraries(oxygine-framework PUBLIC png)
	endif(NOT EMSCRIPTEN)
endif(OX_HAVE_LIBPNG)


if (OX_HAVE_LIBJPEG)
	set(OX_DEFINITIONS	${OX_DEFINITIONS} -DOX_HAVE_LIBJPEG=1)
	if (NOT EMSCRIPTEN)
		if (ANDROID)
			target_include_directories(oxygine-framework INTERFACE ${THIRD_PARTY}//libjpeg)
			target_compile_options(oxygine-framework PRIVATE "-I${THIRD_PARTY}//libjpeg")
		else()
			target_include_directories(oxygine-framework PUBLIC ${THIRD_PARTY}/libjpeg)
		endif()
		# The archive is named once for every platform that uses it: the imported
		# target created in the ANDROID branch above, or a plain -ljpeg name
		# elsewhere.
		target_link_libraries(oxygine-framework PUBLIC jpeg)
	endif(NOT EMSCRIPTEN)
endif(OX_HAVE_LIBJPEG)


if (NOT EMSCRIPTEN)
	target_link_libraries(oxygine-framework PUBLIC z)
endif(NOT EMSCRIPTEN)


# The dialect is the product's, declared once at the root of the consuming
# CMake tree (cxx-standard#02). This fork sets no standard or extension
# policy of its own.

target_compile_definitions(oxygine-framework PUBLIC ${OX_DEFINITIONS})

set(OXYGINE_JS_LIBRARIES
	${OXYGINE_JS_LIBRARIES}
	PARENT_SCOPE)

