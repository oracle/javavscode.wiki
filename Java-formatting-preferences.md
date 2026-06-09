<!--
    Copyright (c) 2023-2026, Oracle and/or its affiliates.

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

## Using `jdk.format.options`
The following formatting options can be specified as key-value pairs in the `jdk.format.options` settings object. 

### Tabs and Idents
| Key | Description | Type | Default |
|---|---|---|---|
| tab-size | Number of spaces to draw when the '\t' character is found in the text; the drawing-engine computes the next multiple of tab-size and continues drawing from that position. | integer | `4` |
| expand-tabs | Whether to expand typed tabs to spaces; number of spaces substituted per typed tab is determined by spaces-per-tab. | boolean | `true` |
| spaces-per-tab | How many spaces to substitute per one typed tab; effective only when expand-tabs is true; does not influence how existing tabs are displayed. | integer | `4` |
| indent-shift-width | How many spaces the formatter should use to indent the inner level of code; independent of tab-size and spaces-per-tab. | integer | `4` |
| absoluteLabelIndent | Absolute Label Indentation | boolean | `false` |
| indentCasesFromSwitch | Indent Case Statements In Switch | boolean | `true` |
| indentTopLevelClassMembers | Indent Top Level Class Members | boolean | `true` |

### Alignment
| Key | Description | Type | Default |
|---|---|---|---|
| alignMultilineAnnotationArgs | Annotation Arguments | boolean | `false` |
| alignMultilineArrayInit | Array Initializer | boolean | `false` |
| alignMultilineAssignment | Assignment | boolean | `false` |
| alignMultilineBinaryOp | Binary Operators | boolean | `false` |
| alignMultilineCallArgs | Method Call Arguments | boolean | `false` |
| alignMultilineDisjunctiveCatchTypes | Disjunctive Catch Types | boolean | `false` |
| alignMultilineExports | Exports | boolean | `false` |
| alignMultilineFor | For | boolean | `false` |
| alignMultilineImplements | Implements List | boolean | `false` |
| alignMultilineLambdaParams | Lambda Parameters | boolean | `false` |
| alignMultilineMethodParams | Method Parameters | boolean | `false` |
| alignMultilineOpens | Opens | boolean | `false` |
| alignMultilineParenthesized | Parenthesized | boolean | `false` |
| alignMultilineProvides | Provides | boolean | `false` |
| alignMultilineTernaryOp | Ternary Operators | boolean | `false` |
| alignMultilineThrows | Throws List | boolean | `false` |
| alignMultilineTryResources | Try Resources | boolean | `false` |

### Inserting New Lines 
| Key | Description | Type | Default |
|---|---|---|---|
| placeCatchOnNewLine | "catch" | boolean | `false` |
| placeElseOnNewLine | "else" | boolean | `false` |
| placeFinallyOnNewLine | "finally" | boolean | `false` |
| placeNewLineAfterModifiers | After modifiers | boolean | `false` |
| placeWhileOnNewLine | "while" | boolean | `false` |

### Java Language Specific 
| Key | Description | Type | Default |
|---|---|---|---|
| blankLinesBeforeEnumClosingBrace | Blank Lines | integer | `0` |
| parensAroundSingularLambdaParam | Braces | boolean | `false` |
| specialElseIf | Special "else if" Treatment | boolean | `true` |
| addOverrideAnnotation | Add Override Annotation | boolean | `true` |
| keepGettersAndSettersTogether | Keep Getters And Setters Together | boolean | `false` |
| makeLocalVarsFinal | Make Generated Local variables Final | boolean | `false` |
| makeParametersFinal | Make Generated Parameters Final | boolean | `false` |
| qualifyFieldAccess | Qualify Field Access | boolean | `false` |
| sortMembersByVisibility | Sort Members By Visibility | boolean | `false` |
| sortMembersInGroups | Sort Members in Groups Alphabetically | boolean | `false` |
| sortUsesDependencies | Ordering | boolean | `true` |
| localVarNamePrefix | Naming | string | `""` |

### Java Doc 
| Key | Description | Type | Default |
|---|---|---|---|
| addLeadingStarInComment | Add Leading Star | boolean | `true` |
| alignJavadocExceptionDescriptions | Align Exception Descriptions | boolean | `false` |
| alignJavadocParameterDescriptions | Align Parameter Descriptions | boolean | `false` |
| alignJavadocReturnDescription | Align Return Value Descriptions | boolean | `false` |
| blankLineAfterJavadocDescription | Add Blank Line After Description | boolean | `true` |
| blankLineAfterJavadocParameterDescriptions | Add Blank Line After Parameter Descriptions | boolean | `false` |
| blankLineAfterJavadocReturnTag | Add Blank Line After Return Tag | boolean | `false` |
| enableBlockCommentFormatting | Format Block Comments | boolean | `false` |
| enableCommentFormatting | Enable Comments Formatting | boolean | `true` |
| generateParagraphTagOnBlankLines | Generate "<p>" On Blank Lines | boolean | `false` |
| preserveNewLinesInComments | Preserve New Lines | boolean | `false` |
| wrapCommentText | Wrap Text At Right Margin | boolean | `true` |
| wrapOneLineComment | Wrap One Line Comments | boolean | `true` |

### Imports 
| Key | Description | Type | Default |
|---|---|---|---|
| allowConvertToStarImport | Allow Conversion To Star Import | boolean | `false` |
| allowConvertToStaticStarImport | Allow Conversion To Static Star Import | boolean | `false` |
| importInnerClasses | Import Inner Classes | boolean | `false` |
| preferStaticImports | Prefer Static Imports | boolean | `false` |
| separateImportGroups | Separate Groups | boolean | `true` |
| separateStaticImports | Separate Static Imports | boolean | `false` |
| useFQNs | Use Fully Qualified Names | boolean | `false` |
| usePackageImport | Use Package Imports | boolean | `false` |
| useSingleClassImport | Use Single Class Imports | boolean | `true` |

### Line Wrapping 
| Key | Description | Type | Default |
|---|---|---|---|
| wrapAfterAssignOps | Wrap After Assignment Operators | boolean | `false` |
| wrapAfterBinaryOps | Wrap After Binary Operators | boolean | `false` |
| wrapAfterDisjunctiveCatchBar | Wrap After Bar in Disjunctive Catches | boolean | `false` |
| wrapAfterDotInChainedMethodCalls | Wrap After Dot In Chained Method Call | boolean | `true` |
| wrapAfterLambdaArrow | Wrap After Lambda Arrow | boolean | `false` |
| wrapAfterTernaryOps | Wrap After Ternary Operators | boolean | `false` |
| wrapProvidesWithList | Wrapping | `WRAP_ALWAYS`, `WRAP_IF_LONG`, or `WRAP_NEVER` | `WRAP_NEVER` |

### Examples
In `settings.json` add the following setting to specify:
```
"jdk.format.options": {
    "indent-shift-width": 2,            // set indent-shift-width to 2
     "allowConvertToStarImport": true,  // enable converting to `*` imports
     "enableCommentFormatting": true    // enable formatting in comments
}
```

## Using `jdk.format.settingsPath` (*Deprecated*)

**Note**: The steps below are associated with using the `jdk.format.settingsPath` setting. This is deprecated now, in favour of using the `jdk.format.options` setting described above.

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
