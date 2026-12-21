SET(Protobuf_IMPORT_DIRS shared stream control request .)
FIND_PACKAGE(Protobuf REQUIRED)
INCLUDE_DIRECTORIES(${PROTOBUF_INCLUDE_DIR})
file(GLOB PROTO_FILES
        "shared/*.proto"
        "control/*.proto"
        "request/*.proto"
        "stream/*.proto"
        )

# protoc 3.12 to 3.14, such as on AlmaLinux 9, compiles proto3 optional fields only with
# --experimental_allow_proto3_optional. PROTOBUF_GENERATE_CPP cannot pass options to protoc,
# so the sources are generated here, the same way.
EXECUTE_PROCESS(COMMAND ${Protobuf_PROTOC_EXECUTABLE} --version
        OUTPUT_VARIABLE PROTOC_VERSION_OUTPUT
        OUTPUT_STRIP_TRAILING_WHITESPACE)
STRING(REGEX MATCH "[0-9]+(\\.[0-9]+)+" PROTOC_VERSION "${PROTOC_VERSION_OUTPUT}")
SET(PROTOC_OPTIONS)
IF (PROTOC_VERSION VERSION_LESS "3.15")
    LIST(APPEND PROTOC_OPTIONS --experimental_allow_proto3_optional)
    MESSAGE(STATUS "protoc ${PROTOC_VERSION} needs --experimental_allow_proto3_optional")
ENDIF ()

SET(PROTOC_IMPORT_ARGS)
FOREACH (IMPORT_DIR ${Protobuf_IMPORT_DIRS})
    GET_FILENAME_COMPONENT(ABS_IMPORT_DIR ${IMPORT_DIR} ABSOLUTE)
    LIST(APPEND PROTOC_IMPORT_ARGS -I ${ABS_IMPORT_DIR})
ENDFOREACH ()

SET(PROTO_SRC)
SET(PROTO_HEADER)
FOREACH (PROTO_FILE ${PROTO_FILES})
    GET_FILENAME_COMPONENT(PROTO_DIR ${PROTO_FILE} DIRECTORY)
    GET_FILENAME_COMPONENT(PROTO_NAME ${PROTO_FILE} NAME_WE)
    SET(PB_SRC ${CMAKE_CURRENT_BINARY_DIR}/${PROTO_NAME}.pb.cc)
    SET(PB_HEADER ${CMAKE_CURRENT_BINARY_DIR}/${PROTO_NAME}.pb.h)
    # The file's own folder comes first, so the outputs are named after the file alone.
    ADD_CUSTOM_COMMAND(
            OUTPUT ${PB_SRC} ${PB_HEADER}
            COMMAND ${Protobuf_PROTOC_EXECUTABLE}
            ARGS ${PROTOC_OPTIONS} --cpp_out ${CMAKE_CURRENT_BINARY_DIR} -I ${PROTO_DIR} ${PROTOC_IMPORT_ARGS} ${PROTO_FILE}
            DEPENDS ${PROTO_FILE} ${Protobuf_PROTOC_EXECUTABLE}
            COMMENT "Running cpp protocol buffer compiler on ${PROTO_FILE}"
            VERBATIM)
    LIST(APPEND PROTO_SRC ${PB_SRC})
    LIST(APPEND PROTO_HEADER ${PB_HEADER})
ENDFOREACH ()
SET_SOURCE_FILES_PROPERTIES(${PROTO_SRC} ${PROTO_HEADER} PROPERTIES GENERATED TRUE)

ADD_LIBRARY(carta-protobuf ${PROTO_HEADER} ${PROTO_SRC})
