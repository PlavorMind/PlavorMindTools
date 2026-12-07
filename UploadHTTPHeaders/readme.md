# UploadHTTPHeaders
## Settings
| Setting | Description | Default |
| - | - | - |
| `$wgUHHApplyCSPToDeletedUploads` | Whether to apply Content Security Policy for uploaded files from MediaWiki core when viewing an uploaded file that is deleted. Requires `$wgCSPUploadEntryPoint` to be set to `true`. | `false` |
| `$wgUHHEnable` | Whether to enable UploadHTTPHeaders tool | `false` |

* `$wgUHHApplyCSPToDeletedUploads` uses same Content Security Policy that MediaWiki core applies when viewing an uploaded file.
