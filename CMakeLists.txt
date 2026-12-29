cmake_minimum_required(VERSION 3.22)

project(Struay VERSION 0.3.0 LANGUAGES C CXX)

set(CMAKE_CXX_STANDARD 20)
set(CMAKE_CXX_STANDARD_REQUIRED ON)
set_property(GLOBAL PROPERTY USE_FOLDERS ON)

add_subdirectory(JUCE)

set(STRUAY_SOURCES
    src/PluginProcessor.cpp
    src/PluginEditor.cpp
    src/SampleLibrary.cpp)

set(STRUAY_DEFINITIONS
    JUCE_WEB_BROWSER=0
    JUCE_USE_CURL=0
    JUCE_VST3_CAN_REPLACE_VST2=0
    JUCE_DISPLAY_SPLASH_SCREEN=0
    JUCE_REPORT_APP_USAGE=0
    JUCE_USE_FLAC=1
    JUCE_USE_OGGVORBIS=0
    JUCE_USE_MP3AUDIOFORMAT=0)

# During development the samples are picked up straight from this checkout. Turn off for a build other people will get.
option(STRUAY_DEV_SAMPLES "Also look for samples in this checkout" ON)
if(STRUAY_DEV_SAMPLES)
    list(APPEND STRUAY_DEFINITIONS STRUAY_DEV_SAMPLE_DIR="${CMAKE_SOURCE_DIR}/samples/SalamanderGrandPiano")
endif()

# Logic and GarageBand only load Audio Units.
set(STRUAY_FORMATS VST3 Standalone)
if(APPLE)
    list(APPEND STRUAY_FORMATS AU)
endif()

juce_add_plugin(Struay
    COMPANY_NAME "Fintonlabs"
    BUNDLE_ID com.fintonlabs.struay
    PLUGIN_MANUFACTURER_CODE Fntl
    PLUGIN_CODE Stry
    FORMATS ${STRUAY_FORMATS}
    PRODUCT_NAME "Struay"
    IS_SYNTH TRUE
    NEEDS_MIDI_INPUT TRUE
    NEEDS_MIDI_OUTPUT FALSE
    IS_MIDI_EFFECT FALSE
    EDITOR_WANTS_KEYBOARD_FOCUS FALSE
    COPY_PLUGIN_AFTER_BUILD FALSE
    VST3_CATEGORIES Instrument Piano Sampler
    AU_MAIN_TYPE kAudioUnitType_MusicDevice
    NEEDS_WEB_BROWSER FALSE
    NEEDS_CURL FALSE)

# CLAP, through clap-juce-extensions: a local checkout with -DSTRUAY_CLAP_PATH, otherwise the pinned commit is fetched.
# CLAP_ID never changes: hosts find the plug-in by it.
set(STRUAY_CLAP_PATH "" CACHE PATH "Path to a clap-juce-extensions checkout (optional)")
if(STRUAY_CLAP_PATH)
    add_subdirectory("${STRUAY_CLAP_PATH}" clap-juce-extensions EXCLUDE_FROM_ALL)
else()
    include(FetchContent)
    FetchContent_Declare(clap-juce-extensions GIT_REPOSITORY https://github.com/free-audio/clap-juce-extensions.git GIT_TAG 7adee3a1bd4684d4caa5601100e364abccff4b4d)
    FetchContent_MakeAvailable(clap-juce-extensions)
endif()
clap_juce_extensions_plugin(TARGET Struay CLAP_ID "com.fintonlabs.struay" CLAP_FEATURES instrument sampler)

target_sources(Struay PRIVATE ${STRUAY_SOURCES})
target_compile_definitions(Struay PUBLIC ${STRUAY_DEFINITIONS})

target_link_libraries(Struay
    PRIVATE
        juce::juce_audio_utils
        juce::juce_dsp
    PUBLIC
        juce::juce_recommended_config_flags
        juce::juce_recommended_lto_flags)

if(MSVC)
    target_compile_options(Struay PRIVATE /W4 /fp:fast)
endif()

# Offline check: plays every preset through the processor and writes WAV files.
juce_add_console_app(StruayRenderTest PRODUCT_NAME "StruayRenderTest")
target_sources(StruayRenderTest PRIVATE tests/RenderTest.cpp ${STRUAY_SOURCES})
target_include_directories(StruayRenderTest PRIVATE src)
target_compile_definitions(StruayRenderTest PRIVATE ${STRUAY_DEFINITIONS} JucePlugin_Name="Struay")
target_link_libraries(StruayRenderTest
    PRIVATE
        juce::juce_audio_utils
        juce::juce_dsp
        juce::juce_recommended_config_flags)

# Host check: loads the built VST3 (or, on a Mac, the Audio Unit) through JUCE's own host, as a DAW would.
juce_add_console_app(StruayHostTest PRODUCT_NAME "StruayHostTest")
target_sources(StruayHostTest PRIVATE tests/HostTest.cpp)
target_compile_definitions(StruayHostTest PRIVATE
    JUCE_PLUGINHOST_VST3=1
    JUCE_PLUGINHOST_AU=$<BOOL:${APPLE}>
    JUCE_WEB_BROWSER=0
    JUCE_USE_CURL=0)
target_link_libraries(StruayHostTest
    PRIVATE
        juce::juce_audio_processors
        juce::juce_recommended_config_flags)
add_dependencies(StruayHostTest Struay_VST3)
if(APPLE)
    target_link_libraries(StruayHostTest PRIVATE "-framework CoreAudioKit")
    add_dependencies(StruayHostTest Struay_AU)
endif()
