# *******************************************************************************
# Copyright (c) 2026 Contributors to the Eclipse Foundation
#
# See the NOTICE file(s) distributed with this work for additional
# information regarding copyright ownership.
#
# This program and the accompanying materials are made available under the
# terms of the Apache License Version 2.0 which is available at
# https://www.apache.org/licenses/LICENSE-2.0
#
# SPDX-License-Identifier: Apache-2.0
# *******************************************************************************

filegroup(
    name = "cli",
    srcs = ["codeql/codeql"],
    data = glob(["codeql/**"]),
    visibility = ["//visibility:public"],
)

# CodeQL's own C/C++ query pack, part of the bundle and pre-compiled.
filegroup(
    name = "cpp_queries",
    srcs = glob(
        ["codeql/qlpacks/codeql/cpp-queries/**"],
        allow_empty = False,
    ),
    visibility = ["//visibility:public"],
)

# Its qlpack.yml. The glob matches exactly one file: the directory is the pack
# version, which changes with the bundle.
filegroup(
    name = "cpp_queries_qlpack",
    srcs = glob(
        ["codeql/qlpacks/codeql/cpp-queries/*/qlpack.yml"],
        allow_empty = False,
    ),
    visibility = ["//visibility:public"],
)
