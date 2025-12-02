<!--
    Copyright (c) 2023-2025, Oracle and/or its affiliates.

    Licensed to the Apache Software Foundation (ASF) under one
    or more contributor license agreements.  See the NOTICE file
    distributed with this work for additional information
    regarding copyright ownership.  The ASF licenses this file
    to you under the Apache License, Version 2.0 (the
    "License"); you may not use this file except in compliance
    with the License.  You may obtain a copy of the License at

      http://www.apache.org/licenses/LICENSE-2.0

    Unless required by applicable law or agreed to in writing,
    software distributed under the License is distributed on an
    "AS IS" BASIS, WITHOUT WARRANTIES OR CONDITIONS OF ANY
    KIND, either express or implied.  See the License for the
    specific language governing permissions and limitations
    under the License.

-->
Follow the steps given below to setup the custom hints preferences:

1. Install Apache NetBeans IDE.
2. Configure your Java hint preferences in NetBeans: \
     Menu: Apache Netbeans | Settings... | Editor | Hints \
     In the "Language" drop-down: Choose "Java"
3. Press "Export" button (lower left corner)
<img width="824" alt="385061255-ae1c7414-944a-4e4f-80bd-61d2a173e7ec" src="https://github.com/user-attachments/assets/5b7596df-6324-43ed-abd5-53f61aa0c73c">

4. Set the `jdk.hints.preferences` setting in VS Code: \
     In VS Code, open the "Command Palette" (Ctrl+Shift+P) \
     Type "Preferences: Open User Settings (JSON)" \
     Set the following property:

     `"jdk.hints.preferences": "PATH_TO_EXPORTED_NETBEANS_HINTS_PREFERENCES_XML"`

Your custom Java hint preferences should now be honoured by the "Oracle Java" extension in VS Code.

While it may not be the perfect solution, performing this task should be a one-time requirement, unless you find yourself regularly adjusting your hints preferences.