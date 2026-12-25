
# --------------------------------------------------
# AEROSHI RELEASE KEY
# Temporary CI key. Real signing happens after build.
# --------------------------------------------------

keystore(
    name = "buck_dummy_keystore",
    store = "buck-dummy.jks",
    properties = "buck-dummy.keystore.properties",
)

# --------------------------------------------------
# ANDROID RESOURCES
# --------------------------------------------------

android_resource(
    name = "aeroshi_res",
    package = "com.scott.aeroshi",
    res = "kotlin/res",
    visibility = ["PUBLIC"],
)

# --------------------------------------------------
# NATIVE LIBRARIES
# Includes libcore.so, libffmpeg.so, libdav1d.so
# --------------------------------------------------

prebuilt_native_library(
    name = "aeroshi_native",
    native_libs = "jniLibs",
    visibility = ["PUBLIC"],
)

# --------------------------------------------------
# KOTLIN + JETPACK COMPOSE
# --------------------------------------------------

android_library(
    name = "aeroshi_code",
    srcs = glob(["kotlin/**/*.kt"]),
    language = "KOTLIN",

    kotlin_compiler_plugins = {
        "//third_party/maven/org/jetbrains/kotlin/kotlin-compose-compiler-plugin-embeddable:kotlin-compose-compiler-plugin-embeddable": {},
        "//third_party/maven/org/jetbrains/kotlin/kotlin-serialization-compiler-plugin-embeddable:kotlin-serialization-compiler-plugin-embeddable": {},
    },

    deps = [
        ":aeroshi_res",

        # AndroidX
        "//third_party/maven/androidx/core/core:core",
        "//third_party/maven/androidx/lifecycle/lifecycle-runtime-ktx:lifecycle-runtime-ktx",
        "//third_party/maven/androidx/activity/activity-compose:activity-compose",
        "//third_party/maven/androidx/datastore/datastore-preferences:datastore-preferences",
        "//third_party/maven/androidx/lifecycle/lifecycle-viewmodel-compose:lifecycle-viewmodel-compose",

        # Compose
        "//third_party/maven/androidx/compose/ui/ui:ui",
        "//third_party/maven/androidx/compose/ui/ui-graphics:ui-graphics",
        "//third_party/maven/androidx/compose/foundation/foundation:foundation",
        "//third_party/maven/androidx/compose/animation/animation:animation",
        "//third_party/maven/androidx/compose/material3/material3:material3",

        # Media3
        "//third_party/maven/androidx/media3/media3-exoplayer:media3-exoplayer",
        "//third_party/maven/androidx/media3/media3-ui:media3-ui",

        # Other libraries
        "//third_party/maven/com/composables/icons-lucide-cmp:icons-lucide-cmp",
        "//third_party/maven/io/github/kyant0/shapes:shapes",
        "//third_party/maven/com/github/bumptech/glide/glide:glide",
        "//third_party/maven/com/github/bumptech/glide/compose:compose",
        "//third_party/maven/org/jetbrains/kotlinx/kotlinx-serialization-json:kotlinx-serialization-json",
    ],
)

# --------------------------------------------------
# RELEASE APK
# --------------------------------------------------

android_binary(
    name = "aeroshi_release",

    manifest_skeleton = "kotlin/AndroidManifest.xml",

    manifest_entries = {
        "namespace": "com.scott.aeroshi",
        "application_id": "com.scott.aeroshi",
        "min_sdk_version": 29,
        "target_sdk_version": 37,
        "version_code": "1",
        "version_name": "1.0.0",
    },

    package_type = "release",
    android_sdk_proguard_config = "optimized",
    proguard_config = "proguard-rules.pro",

    cpu_filters = ["arm64"],
    use_split_dex = True,

    keystore = ":buck_dummy_keystore",

    deps = [
        ":aeroshi_code",
        ":aeroshi_res",
        ":aeroshi_native",
        "prelude//toolchains/android/third-party:kotlin-stdlib",
    ],
)
