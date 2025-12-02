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
Follow the steps given below to setup the custom formatter preferences:
1. Install NetBeans.
2. Configure your Java formatting preferences in NetBeans: \
     Menu: Apache Netbeans | Settings... | Editor | Formatting \
     In the "Language" drop-down: Choose "Java"
3. Press "Export" button (lower left corner)
4. Check the "Editor" and "Formatting" checkboxes.
<img width="795" alt="image" src="https://github.com/oracle/javavscode/assets/55803675/38037fa6-2f11-403a-8ce9-11d1fd0044a7">

5. Export the options as a .zip file, e.g. "MyNetBeansJavaFormatting.zip"
6. Set the `jdk.format.settingsPath` setting in VS Code: \
     In VS Code, open the "Command Palette" (Ctrl+Shift+P) \
     Type "Preferences: Open User Settings (JSON)" \
     Set the following property: \
     `"jdk.format.settingsPath": "PATH_TO_EXPORTED_NETBEANS_FORMAT_PREFERENCES_ZIP"`
7. You might also need to make sure that "Editor: Default Formatter" is set to "null" in your VS Code Settings (Ctrl+,).

Your custom Java formatting preferences should now be honoured by the "Oracle Java" extension in VS Code.

While it may not be the perfect solution, performing this task should be a one-time requirement, unless you find yourself regularly adjusting your formatter settings. 