# Audit Greenshot

- Repository: https://github.com/1taufiqab1/greenshot
- Branch: main
- Commit yang diaudit: 95d150702118544c8eb8388f909b16a87e28ce49
- Root tree SHA: d41925c0245629ccf5f4984b7d74009016fbfcb0
- Tree entries: 3033 (321 direktori, 2712 file)
- Total ukuran blob terdaftar: 28582298 byte

## Metode dan status pembacaan

- Checklist hanya boleh dicentang setelah satu pemanggilan `fetch_file` tanpa rentang baris menghasilkan isi lengkap dan blob SHA-nya cocok dengan SHA pada Git tree.
- Untuk setiap file yang dibaca penuh, catat jumlah baris, jumlah karakter, dan kutipan baris terakhir di tabel verifikasi.
- Jika keluaran tampilan terpotong, isi tetap diambil utuh tanpa rentang baris dan dicetak ulang berurutan menurut rentang karakter dari awal sampai akhir; pada setiap pengambilan ulang SHA harus tetap cocok. File baru dicentang setelah seluruh rentang terlihat di konteks, tanpa bagian terlewat.
- File biner tidak dianggap terbaca penuh hanya dari nama, metadata, atau pointer; file tersebut tetap tidak dicentang sampai konten dapat diperiksa dengan utuh.
- Tidak ada file yang dianggap aman hanya karena belum ditemukan dalam pemeriksaan.
- Status pada snapshot ini: 313 dari 2.712 file tercatat selesai dibaca; 2.399 file tetap belum dicentang. `AUDIT.md` sendiri tetap belum dicentang karena blob final setelah pembaruan ini belum dibaca ulang penuh.

## File tree lengkap

Direktori ditampilkan sebagai node tree. Setiap file diawali checklist status baca.

- 📁 `.config/`
  - [ ] `.config/dotnet-tools.json`
- 📁 `.github/`
  - 📁 `.github/agents/`
    - [ ] `.github/agents/release-documentation-specialist.agent.md`
    - [ ] `.github/agents/translation-manager.agent.md`
    - [ ] `.github/agents/translation-manager.md`
  - [ ] `.github/copilot-instructions.md`
  - [ ] `.github/FUNDING.yml`
  - [ ] `.github/github-app.yml`
  - 📁 `.github/ISSUE_TEMPLATE/`
    - [ ] `.github/ISSUE_TEMPLATE/bug_report.yml`
    - [ ] `.github/ISSUE_TEMPLATE/config.yml`
    - [ ] `.github/ISSUE_TEMPLATE/developer-enhancement-report.yml`
    - [ ] `.github/ISSUE_TEMPLATE/feature_request.yml`
  - 📁 `.github/skills/`
    - 📁 `.github/skills/release-documentation/`
      - [ ] `.github/skills/release-documentation/SKILL.md`
  - 📁 `.github/workflows/`
    - [ ] `.github/workflows/choco-publish.yml`
    - [ ] `.github/workflows/claude.yml`
    - [ ] `.github/workflows/issue-hash-batch.yml`
    - [ ] `.github/workflows/issue-hash.yml`
    - [ ] `.github/workflows/purge-cloudflare-cache.yml`
    - [ ] `.github/workflows/recipe-catalog.yml`
    - [ ] `.github/workflows/recipe-pages.yml`
    - [ ] `.github/workflows/release.yml`
    - [ ] `.github/workflows/update-gh-pages.yml`
- [ ] `.gitignore`
- [ ] `AUDIT.md`
- [x] `build-and-deploy.ps1`
- 📁 `chocolatey/`
  - [x] `chocolatey/greenshot.nuspec.template`
  - 📁 `chocolatey/tools/`
    - [x] `chocolatey/tools/chocolateyBeforeModify.ps1`
    - [x] `chocolatey/tools/chocolateyInstall.ps1.template`
    - [x] `chocolatey/tools/chocolateyuninstall.ps1`
- [ ] `CODE_OF_CONDUCT.md`
- [ ] `CONTRIBUTING.md`
- 📁 `docs/`
  - [ ] `docs/capture-user-guide.md`
  - 📁 `docs/changelogs/`
    - [ ] `docs/changelogs/CHANGELOG-1.3.md`
    - [ ] `docs/changelogs/CHANGELOG-1.4.md`
    - [ ] `docs/changelogs/README.md`
  - [ ] `docs/README.md`
  - [ ] `docs/release-management.md`
  - 📁 `docs/vNext/`
    - [ ] `docs/vNext/accessibility.md`
    - [ ] `docs/vNext/async-threading-roadmap.md`
    - [x] `docs/vNext/autostart.md`
    - [ ] `docs/vNext/capture-device.md`
    - [ ] `docs/vNext/capture-recipes.md`
    - [ ] `docs/vNext/capture-tools.md`
    - [ ] `docs/vNext/capture-user-guide.md`
    - [ ] `docs/vNext/code-structure.md`
    - [ ] `docs/vNext/collage.md`
    - [ ] `docs/vNext/custom-uploader.md`
    - [ ] `docs/vNext/destination-definitions.md`
    - [ ] `docs/vNext/editor-panels.md`
    - 📁 `docs/vNext/examples/`
      - [ ] `docs/vNext/examples/cli_ocr_extract.gsrecipe.json`
      - [ ] `docs/vNext/examples/hdr_region_to_file.gsrecipe.json`
      - [ ] `docs/vNext/examples/hdr_window_to_file.gsrecipe.json`
      - [ ] `docs/vNext/examples/region_after_delay.gsrecipe.json`
      - [ ] `docs/vNext/examples/region_blue_border.gsrecipe.json`
      - [ ] `docs/vNext/examples/window_regex_redact.gsrecipe.json`
    - [ ] `docs/vNext/expression-engine.md`
    - [ ] `docs/vNext/external-commands.md`
    - [ ] `docs/vNext/greenboard.md`
    - [ ] `docs/vNext/greenshot-proxy-and-integration.md`
    - [ ] `docs/vNext/hdr.md`
    - [ ] `docs/vNext/hiding-text.md`
    - [ ] `docs/vNext/http.md`
    - [ ] `docs/vNext/image-formats.md`
    - [x] `docs/vNext/image-search.md`
    - 📁 `docs/vNext/images/`
      - [ ] `docs/vNext/images/blur-noise-comparison.png`
    - [ ] `docs/vNext/insert-providers.md`
    - [ ] `docs/vNext/live-capture-for-plugins.md`
    - [ ] `docs/vNext/mcp-server.md`
    - [ ] `docs/vNext/notifications.md`
    - [x] `docs/vNext/plugin-loading.md`
    - [x] `docs/vNext/plugins-and-destinations.md`
    - [ ] `docs/vNext/policies.md`
    - [ ] `docs/vNext/policy-templates-readme.txt`
    - [ ] `docs/vNext/README.md`
    - [ ] `docs/vNext/recipe-contracts-cli-query-plan.md`
    - [ ] `docs/vNext/recipe.schema.json`
    - [ ] `docs/vNext/rubber-band-selection.md`
    - [ ] `docs/vNext/self-service.md`
    - [ ] `docs/vNext/stamps.md`
    - [ ] `docs/vNext/text-recognition.md`
    - 📁 `docs/vNext/translation/`
      - [ ] `docs/vNext/translation/README.md`
      - [ ] `docs/vNext/translation/TRANSLATION_ANALYSIS.md`
      - [ ] `docs/vNext/translation/TRANSLATION_GLOSSARY.md`
      - [ ] `docs/vNext/translation/TRANSLATION_GUIDE.md`
      - [ ] `docs/vNext/translation/TRANSLATION_TOOLS.md`
      - [ ] `docs/vNext/translation/TRANSLATION_WORKFLOW.md`
    - [ ] `docs/vNext/ui-how-to.md`
    - 📁 `docs/vNext/upstream/`
      - [ ] `docs/vNext/upstream/wpf-notifyicon-prompt.md`
    - [ ] `docs/vNext/variables.md`
    - [ ] `docs/vNext/viewer.md`
    - [ ] `docs/vNext/welcome-window.md`
- 📁 `installer/`
  - [x] `installer/appinfo.ini.template`
  - 📁 `installer/portable/`
    - 📁 `installer/portable/App/`
      - 📁 `installer/portable/App/AppInfo/`
        - [ ] `installer/portable/App/AppInfo/appicon_16.png`
        - [ ] `installer/portable/App/AppInfo/appicon_32.png`
        - [ ] `installer/portable/App/AppInfo/appicon.ico`
      - 📁 `installer/portable/App/DefaultData/`
        - 📁 `installer/portable/App/DefaultData/Greenshots/`
          - [ ] `installer/portable/App/DefaultData/Greenshots/dummy.txt`
        - 📁 `installer/portable/App/DefaultData/Settings/`
          - [ ] `installer/portable/App/DefaultData/Settings/dummy.txt`
    - 📁 `installer/portable/Data/`
      - 📁 `installer/portable/Data/Greenshot/`
        - [ ] `installer/portable/Data/Greenshot/dummy.txt`
      - 📁 `installer/portable/Data/Settings/`
        - [ ] `installer/portable/Data/Settings/dummy.txt`
    - 📁 `installer/portable/Other/`
      - 📁 `installer/portable/Other/Source/`
        - [x] `installer/portable/Other/Source/PortableApps.comInstallerCustom.nsh`
  - [x] `installer/validate-installation.ps1`
- [ ] `LICENSE`
- [ ] `nuget.config`
- [x] `prepare-portable.ps1`
- [ ] `README.md`
- [ ] `SECURITY.md`
- 📁 `src/`
  - [ ] `src/.editorconfig`
  - [ ] `src/BannedSymbols.txt`
  - [ ] `src/Directory.Build.props`
  - [ ] `src/Directory.Build.targets`
  - [ ] `src/global.json`
  - 📁 `src/Greenshot/`
    - 📁 `src/Greenshot/Ai/`
      - [x] `src/Greenshot/Ai/AiRecipeIpcHandler.cs`
      - [x] `src/Greenshot/Ai/AiToolAccess.cs`
      - [x] `src/Greenshot/Ai/AiToolCaller.cs`
      - [x] `src/Greenshot/Ai/AiToolCapture.cs`
      - [x] `src/Greenshot/Ai/AiToolIpcHandler.cs`
      - [x] `src/Greenshot/Ai/AiToolRecipes.cs`
      - [x] `src/Greenshot/Ai/AiToolsIpcExtension.cs`
      - [x] `src/Greenshot/Ai/AiWindowRefs.cs`
      - [x] `src/Greenshot/Ai/McpServerStatus.cs`
      - 📁 `src/Greenshot/Ai/ViewModels/`
        - [ ] `src/Greenshot/Ai/ViewModels/AiToolClientViewModel.cs`
        - [ ] `src/Greenshot/Ai/ViewModels/ApprovedRecipeViewModel.cs`
      - 📁 `src/Greenshot/Ai/Views/`
        - [ ] `src/Greenshot/Ai/Views/AiToolsSettingsPage.xaml`
        - [ ] `src/Greenshot/Ai/Views/AiToolsSettingsPage.xaml.cs`
    - [ ] `src/Greenshot/App.config`
    - 📁 `src/Greenshot/Capturing/`
      - [x] `src/Greenshot/Capturing/CaptureDeviceCaptureSource.cs`
      - [ ] `src/Greenshot/Capturing/CapturePrewarm.cs`
      - 📁 `src/Greenshot/Capturing/Controls/`
        - [ ] `src/Greenshot/Capturing/Controls/DrawingLayer.cs`
      - [ ] `src/Greenshot/Capturing/HotspotNumbering.cs`
      - [ ] `src/Greenshot/Capturing/ICaptureWindowPreparer.cs`
      - [ ] `src/Greenshot/Capturing/ImageFeatures.cs`
      - [ ] `src/Greenshot/Capturing/InteractiveCaptureSelector.cs`
      - 📁 `src/Greenshot/Capturing/Overlays/`
        - [ ] `src/Greenshot/Capturing/Overlays/HelpOverlay.cs`
        - [ ] `src/Greenshot/Capturing/Overlays/InfoOverlay.cs`
        - [ ] `src/Greenshot/Capturing/Overlays/SelectionPreviewOverlay.cs`
      - [ ] `src/Greenshot/Capturing/PanelPlacement.cs`
      - [ ] `src/Greenshot/Capturing/TitleFix.cs`
      - 📁 `src/Greenshot/Capturing/Tools/`
        - [ ] `src/Greenshot/Capturing/Tools/FixedCaptureArea.cs`
        - [ ] `src/Greenshot/Capturing/Tools/FixedSizeCaptureTool.cs`
        - [ ] `src/Greenshot/Capturing/Tools/RegionCaptureTool.cs`
        - [ ] `src/Greenshot/Capturing/Tools/TextCaptureTool.cs`
      - 📁 `src/Greenshot/Capturing/ViewModels/`
        - [ ] `src/Greenshot/Capturing/ViewModels/CaptureDevicePreviewViewModel.cs`
        - [ ] `src/Greenshot/Capturing/ViewModels/InfoPanelViewModel.cs`
      - 📁 `src/Greenshot/Capturing/Views/`
        - [ ] `src/Greenshot/Capturing/Views/CaptureDevicePreviewWindow.xaml`
        - [ ] `src/Greenshot/Capturing/Views/CaptureDevicePreviewWindow.xaml.cs`
        - [ ] `src/Greenshot/Capturing/Views/CaptureWindow.Hotspots.cs`
        - [ ] `src/Greenshot/Capturing/Views/CaptureWindow.xaml`
        - [ ] `src/Greenshot/Capturing/Views/CaptureWindow.xaml.cs`
        - [ ] `src/Greenshot/Capturing/Views/InfoPanelView.xaml`
        - [ ] `src/Greenshot/Capturing/Views/InfoPanelView.xaml.cs`
      - [ ] `src/Greenshot/Capturing/ZoomerPlacement.cs`
    - 📁 `src/Greenshot/Configuration/`
      - [x] `src/Greenshot/Configuration/EditionDefaults.cs`
      - [ ] `src/Greenshot/Configuration/IWin10Configuration.cs`
      - [ ] `src/Greenshot/Configuration/Win10ConfigurationImpl.cs`
    - 📁 `src/Greenshot/Controls/`
      - [ ] `src/Greenshot/Controls/ListviewWithDestinationComparer.cs`
    - 📁 `src/Greenshot/Destinations/`
      - [x] `src/Greenshot/Destinations/ClipboardDestination.cs`
      - [x] `src/Greenshot/Destinations/DestinationWindowDestination.cs`
      - [x] `src/Greenshot/Destinations/EmailDestination.cs`
      - [x] `src/Greenshot/Destinations/FileDestination.cs`
      - [x] `src/Greenshot/Destinations/FileWithDialogDestination.cs`
      - 📁 `src/Greenshot/Destinations/ImageSearch/`
        - [x] `src/Greenshot/Destinations/ImageSearch/FormPostPage.cs`
        - [x] `src/Greenshot/Destinations/ImageSearch/ImageSearchDestination.cs`
        - [x] `src/Greenshot/Destinations/ImageSearch/ImageSearchEngine.cs`
      - [x] `src/Greenshot/Destinations/PickerDestination.cs`
      - [ ] `src/Greenshot/Destinations/PrinterDestination.cs`
      - [x] `src/Greenshot/Destinations/Win10OcrDestination.cs`
      - [x] `src/Greenshot/Destinations/Win10ShareDestination.cs`
    - [ ] `src/Greenshot/Greenshot.Credentials.template`
    - [ ] `src/Greenshot/Greenshot.csproj`
    - [ ] `src/Greenshot/greenshot.manifest`
    - [x] `src/Greenshot/GreenshotMain.cs`
    - 📁 `src/Greenshot/Helpers/`
      - [x] `src/Greenshot/Helpers/ApplicationStartupHelper.cs`
      - [x] `src/Greenshot/Helpers/CaptureHelper.cs`
      - 📁 `src/Greenshot/Helpers/Entities/`
        - [x] `src/Greenshot/Helpers/Entities/UpdateFeed.cs`
      - [x] `src/Greenshot/Helpers/GreenshotCommandLine.cs`
      - [ ] `src/Greenshot/Helpers/GreenshotEdition.cs`
      - [ ] `src/Greenshot/Helpers/GreenshotModuleAttribute.cs`
      - [ ] `src/Greenshot/Helpers/IniListener.cs`
      - [x] `src/Greenshot/Helpers/MailHelper.cs`
      - [ ] `src/Greenshot/Helpers/NotifyIconTextHelper.cs`
      - [ ] `src/Greenshot/Helpers/PrintHelper.cs`
      - [ ] `src/Greenshot/Helpers/PrintOptions.cs`
      - [ ] `src/Greenshot/Helpers/ResourceMutex.cs`
      - [ ] `src/Greenshot/Helpers/RestartManagerHelper.cs`
      - [ ] `src/Greenshot/Helpers/SoundHelper.cs`
      - [x] `src/Greenshot/Helpers/StartupHelper.cs`
      - [x] `src/Greenshot/Helpers/UpdateService.cs`
    - 📁 `src/Greenshot/icons/`
      - 📁 `src/Greenshot/icons/applicationIcon/`
        - [ ] `src/Greenshot/icons/applicationIcon/90.png`
        - [ ] `src/Greenshot/icons/applicationIcon/Greenshot-cli.ico`
        - [ ] `src/Greenshot/icons/applicationIcon/Greenshot-cli.svg`
        - [ ] `src/Greenshot/icons/applicationIcon/Greenshot-MCP.ico`
        - [ ] `src/Greenshot/icons/applicationIcon/Greenshot-MCP.svg`
        - [ ] `src/Greenshot/icons/applicationIcon/Greenshot-Proxy.ico`
        - [ ] `src/Greenshot/icons/applicationIcon/Greenshot-Proxy.svg`
        - [ ] `src/Greenshot/icons/applicationIcon/Greenshot.ico`
        - [ ] `src/Greenshot/icons/applicationIcon/Greenshot.svg`
        - [ ] `src/Greenshot/icons/applicationIcon/icon.ico`
        - 📁 `src/Greenshot/icons/applicationIcon/png/`
          - 📁 `src/Greenshot/icons/applicationIcon/png/Greenshot/`
            - [ ] `src/Greenshot/icons/applicationIcon/png/Greenshot/Greenshot-16.png`
            - [ ] `src/Greenshot/icons/applicationIcon/png/Greenshot/Greenshot-20.png`
            - [ ] `src/Greenshot/icons/applicationIcon/png/Greenshot/Greenshot-24.png`
            - [ ] `src/Greenshot/icons/applicationIcon/png/Greenshot/Greenshot-256.png`
            - [ ] `src/Greenshot/icons/applicationIcon/png/Greenshot/Greenshot-32.png`
            - [ ] `src/Greenshot/icons/applicationIcon/png/Greenshot/Greenshot-40.png`
            - [ ] `src/Greenshot/icons/applicationIcon/png/Greenshot/Greenshot-48.png`
            - [ ] `src/Greenshot/icons/applicationIcon/png/Greenshot/Greenshot-64.png`
          - 📁 `src/Greenshot/icons/applicationIcon/png/Greenshot-cli/`
            - [ ] `src/Greenshot/icons/applicationIcon/png/Greenshot-cli/Greenshot-cli-16.png`
            - [ ] `src/Greenshot/icons/applicationIcon/png/Greenshot-cli/Greenshot-cli-20.png`
            - [ ] `src/Greenshot/icons/applicationIcon/png/Greenshot-cli/Greenshot-cli-24.png`
            - [ ] `src/Greenshot/icons/applicationIcon/png/Greenshot-cli/Greenshot-cli-256.png`
            - [ ] `src/Greenshot/icons/applicationIcon/png/Greenshot-cli/Greenshot-cli-32.png`
            - [ ] `src/Greenshot/icons/applicationIcon/png/Greenshot-cli/Greenshot-cli-40.png`
            - [ ] `src/Greenshot/icons/applicationIcon/png/Greenshot-cli/Greenshot-cli-48.png`
            - [ ] `src/Greenshot/icons/applicationIcon/png/Greenshot-cli/Greenshot-cli-64.png`
          - 📁 `src/Greenshot/icons/applicationIcon/png/Greenshot-MCP/`
            - [ ] `src/Greenshot/icons/applicationIcon/png/Greenshot-MCP/Greenshot-MCP-16.png`
            - [ ] `src/Greenshot/icons/applicationIcon/png/Greenshot-MCP/Greenshot-MCP-20.png`
            - [ ] `src/Greenshot/icons/applicationIcon/png/Greenshot-MCP/Greenshot-MCP-24.png`
            - [ ] `src/Greenshot/icons/applicationIcon/png/Greenshot-MCP/Greenshot-MCP-256.png`
            - [ ] `src/Greenshot/icons/applicationIcon/png/Greenshot-MCP/Greenshot-MCP-32.png`
            - [ ] `src/Greenshot/icons/applicationIcon/png/Greenshot-MCP/Greenshot-MCP-40.png`
            - [ ] `src/Greenshot/icons/applicationIcon/png/Greenshot-MCP/Greenshot-MCP-48.png`
            - [ ] `src/Greenshot/icons/applicationIcon/png/Greenshot-MCP/Greenshot-MCP-64.png`
          - 📁 `src/Greenshot/icons/applicationIcon/png/Greenshot-Proxy/`
            - [ ] `src/Greenshot/icons/applicationIcon/png/Greenshot-Proxy/Greenshot-Proxy-16.png`
            - [ ] `src/Greenshot/icons/applicationIcon/png/Greenshot-Proxy/Greenshot-Proxy-20.png`
            - [ ] `src/Greenshot/icons/applicationIcon/png/Greenshot-Proxy/Greenshot-Proxy-24.png`
            - [ ] `src/Greenshot/icons/applicationIcon/png/Greenshot-Proxy/Greenshot-Proxy-256.png`
            - [ ] `src/Greenshot/icons/applicationIcon/png/Greenshot-Proxy/Greenshot-Proxy-32.png`
            - [ ] `src/Greenshot/icons/applicationIcon/png/Greenshot-Proxy/Greenshot-Proxy-40.png`
            - [ ] `src/Greenshot/icons/applicationIcon/png/Greenshot-Proxy/Greenshot-Proxy-48.png`
            - [ ] `src/Greenshot/icons/applicationIcon/png/Greenshot-Proxy/Greenshot-Proxy-64.png`
        - [ ] `src/Greenshot/icons/applicationIcon/preview.png`
      - [ ] `src/Greenshot/icons/arrow_redo.png`
      - [ ] `src/Greenshot/icons/arrow_rollback.png`
      - [ ] `src/Greenshot/icons/arrow_undo.png`
      - [ ] `src/Greenshot/icons/cancel.png`
      - [ ] `src/Greenshot/icons/cross.png`
      - [ ] `src/Greenshot/icons/cut.png`
      - [ ] `src/Greenshot/icons/delete.png`
      - [ ] `src/Greenshot/icons/filter_blur.png`
      - [ ] `src/Greenshot/icons/filter_pixelate.png`
      - [ ] `src/Greenshot/icons/folder_explore.png`
      - [ ] `src/Greenshot/icons/folder-open-image.png`
      - [ ] `src/Greenshot/icons/font_color.png`
      - [ ] `src/Greenshot/icons/freehand.png`
      - 📁 `src/Greenshot/icons/fugue/`
        - [ ] `src/Greenshot/icons/fugue/arrow-resize.png`
        - [ ] `src/Greenshot/icons/fugue/clipboard-paste-image.png`
        - [ ] `src/Greenshot/icons/fugue/clipboard.png`
        - [ ] `src/Greenshot/icons/fugue/color-swatch.png`
        - [ ] `src/Greenshot/icons/fugue/cross.png`
        - [ ] `src/Greenshot/icons/fugue/cursor.png`
        - [ ] `src/Greenshot/icons/fugue/disk-black.png`
        - [ ] `src/Greenshot/icons/fugue/edit-alignment-center.png`
        - [ ] `src/Greenshot/icons/fugue/edit-alignment-right.png`
        - [ ] `src/Greenshot/icons/fugue/edit-alignment.png`
        - [ ] `src/Greenshot/icons/fugue/edit-blur.png`
        - [ ] `src/Greenshot/icons/fugue/edit-bold.png`
        - [ ] `src/Greenshot/icons/fugue/edit-italic.png`
        - [ ] `src/Greenshot/icons/fugue/edit-pixelate.png`
        - [ ] `src/Greenshot/icons/fugue/edit-underline.png`
        - [ ] `src/Greenshot/icons/fugue/edit-vertical-alignment-middle.png`
        - [ ] `src/Greenshot/icons/fugue/edit-vertical-alignment-top.png`
        - [ ] `src/Greenshot/icons/fugue/edit-vertical-alignment.png`
        - [ ] `src/Greenshot/icons/fugue/filter_base.pdn`
        - [ ] `src/Greenshot/icons/fugue/filter_highlight_area.png`
        - [ ] `src/Greenshot/icons/fugue/filter_highlight_grayscale.png`
        - [ ] `src/Greenshot/icons/fugue/filter_highlight_text.png`
        - [ ] `src/Greenshot/icons/fugue/gear.png`
        - [ ] `src/Greenshot/icons/fugue/highlighter-color.png`
        - [ ] `src/Greenshot/icons/fugue/highlighter-text.png`
        - [ ] `src/Greenshot/icons/fugue/image-blur.png`
        - [ ] `src/Greenshot/icons/fugue/image-pixelate.png`
        - [ ] `src/Greenshot/icons/fugue/images.png`
        - [ ] `src/Greenshot/icons/fugue/layer-shape-arrow.png`
        - [ ] `src/Greenshot/icons/fugue/layer-shape-ellipse.png`
        - [ ] `src/Greenshot/icons/fugue/layer-shape-line.png`
        - [ ] `src/Greenshot/icons/fugue/layer-shape-text.png`
        - [ ] `src/Greenshot/icons/fugue/layer-shape.png`
        - [ ] `src/Greenshot/icons/fugue/magnifier-zoom-actual.png`
        - [ ] `src/Greenshot/icons/fugue/magnifier-zoom-fit.png`
        - [ ] `src/Greenshot/icons/fugue/magnifier-zoom-in.png`
        - [ ] `src/Greenshot/icons/fugue/magnifier-zoom-out.png`
        - [ ] `src/Greenshot/icons/fugue/magnifier-zoom.png`
        - [ ] `src/Greenshot/icons/fugue/magnifier.png`
        - [ ] `src/Greenshot/icons/fugue/mail-open-image.png`
        - [ ] `src/Greenshot/icons/fugue/minus-circle.png`
        - [ ] `src/Greenshot/icons/fugue/money-coin.png`
        - [ ] `src/Greenshot/icons/fugue/paint-can-color-bg.png`
        - [ ] `src/Greenshot/icons/fugue/paint-can-color.png`
        - [ ] `src/Greenshot/icons/fugue/pencil-color-bg.png`
        - [ ] `src/Greenshot/icons/fugue/pencil-color.png`
        - [ ] `src/Greenshot/icons/fugue/printer.png`
        - [ ] `src/Greenshot/icons/fugue/question.png`
        - [ ] `src/Greenshot/icons/fugue/ruler-crop.png`
        - [ ] `src/Greenshot/icons/fugue/scissors.png`
        - [ ] `src/Greenshot/icons/fugue/slash.png`
        - [ ] `src/Greenshot/icons/fugue/tick.png`
      - [ ] `src/Greenshot/icons/heart.png`
      - [ ] `src/Greenshot/icons/help.png`
      - [ ] `src/Greenshot/icons/highlighter.png`
      - [ ] `src/Greenshot/icons/layer-rotate-left.png`
      - [ ] `src/Greenshot/icons/layer-rotate.png`
      - [ ] `src/Greenshot/icons/page_copy.png`
      - [ ] `src/Greenshot/icons/palette.png`
      - [ ] `src/Greenshot/icons/picture_save.png`
      - [ ] `src/Greenshot/icons/picture_saveas.png`
      - [ ] `src/Greenshot/icons/picture_to_clipboard.png`
      - [ ] `src/Greenshot/icons/pipette.png`
      - [ ] `src/Greenshot/icons/printer.png`
      - [ ] `src/Greenshot/icons/propertyitemcontainer.gif`
      - [ ] `src/Greenshot/icons/redo.png`
      - [ ] `src/Greenshot/icons/ruler-crop.png`
      - [ ] `src/Greenshot/icons/shadow.png`
      - [ ] `src/Greenshot/icons/shape_arrow_add.png`
      - [ ] `src/Greenshot/icons/shape_arrowheads.png`
      - [ ] `src/Greenshot/icons/shape_copy.png`
      - [ ] `src/Greenshot/icons/shape_ellipse_add.png`
      - [ ] `src/Greenshot/icons/shape_ellipse_delete.png`
      - [ ] `src/Greenshot/icons/shape_line.png`
      - [ ] `src/Greenshot/icons/shape_paste.png`
      - [ ] `src/Greenshot/icons/shape_square_add.png`
      - [ ] `src/Greenshot/icons/shape_square_bordercolor.png`
      - [ ] `src/Greenshot/icons/shape_square_delete.png`
      - [ ] `src/Greenshot/icons/shape_square_fillcolor.png`
      - [ ] `src/Greenshot/icons/text_bold.png`
      - [ ] `src/Greenshot/icons/text_dropcaps.png`
      - [ ] `src/Greenshot/icons/text_italic.png`
      - [ ] `src/Greenshot/icons/text_underline.png`
      - [ ] `src/Greenshot/icons/textfield_delete.png`
      - [ ] `src/Greenshot/icons/undo.png`
      - [ ] `src/Greenshot/icons/wand-hat.png`
      - [ ] `src/Greenshot/icons/wrench_orange.png`
      - [ ] `src/Greenshot/icons/wrench.png`
      - [ ] `src/Greenshot/icons/zoom.png`
    - 📁 `src/Greenshot/Ipc/`
      - 📁 `src/Greenshot/Ipc/BrowserExtension/`
        - [x] `src/Greenshot/Ipc/BrowserExtension/BrowserContextTracker.cs`
        - [x] `src/Greenshot/Ipc/BrowserExtension/BrowserExtensionIpcExtension.cs`
        - [x] `src/Greenshot/Ipc/BrowserExtension/BrowserExtensionRecipes.cs`
        - [x] `src/Greenshot/Ipc/BrowserExtension/ExtensionOriginPolicy.cs`
        - [x] `src/Greenshot/Ipc/BrowserExtension/ImportCaptureDecoder.cs`
      - 📁 `src/Greenshot/Ipc/Cli/`
        - [ ] `src/Greenshot/Ipc/Cli/CliCommandParser.cs`
        - [ ] `src/Greenshot/Ipc/Cli/CliTextRenderer.cs`
        - [ ] `src/Greenshot/Ipc/Cli/CommandlineArgumentBinder.cs`
      - [ ] `src/Greenshot/Ipc/IIpcCommandExtension.cs`
      - [x] `src/Greenshot/Ipc/IpcClientVerifier.cs`
      - [ ] `src/Greenshot/Ipc/IpcEnvelope.cs`
      - [ ] `src/Greenshot/Ipc/IpcParsedCommand.cs`
      - [x] `src/Greenshot/Ipc/IpcRequestContext.cs`
      - [x] `src/Greenshot/Ipc/IpcSecurityDispatcher.cs`
      - [ ] `src/Greenshot/Ipc/NamedPipeClient.cs`
      - [x] `src/Greenshot/Ipc/NamedPipeEndpoint.cs`
      - [x] `src/Greenshot/Ipc/NamedPipeServer.cs`
      - [x] `src/Greenshot/Ipc/PipeClientProcess.cs`
    - 📁 `src/Greenshot/Languages/`
      - [ ] `src/Greenshot/Languages/greenshot.ar-SY.ini`
      - [ ] `src/Greenshot/Languages/greenshot.ca-CA.ini`
      - [ ] `src/Greenshot/Languages/greenshot.cs-CZ.ini`
      - [ ] `src/Greenshot/Languages/greenshot.da-DK.ini`
      - [ ] `src/Greenshot/Languages/greenshot.de-DE.ini`
      - [ ] `src/Greenshot/Languages/greenshot.de-x-franconia.ini`
      - [ ] `src/Greenshot/Languages/greenshot.el-GR.ini`
      - [ ] `src/Greenshot/Languages/greenshot.en-US.ini`
      - [ ] `src/Greenshot/Languages/greenshot.es-ES.ini`
      - [ ] `src/Greenshot/Languages/greenshot.et-EE.ini`
      - [ ] `src/Greenshot/Languages/greenshot.fa-IR.ini`
      - [ ] `src/Greenshot/Languages/greenshot.fi-FI.ini`
      - [ ] `src/Greenshot/Languages/greenshot.fr-FR.ini`
      - [ ] `src/Greenshot/Languages/greenshot.fr-QC.ini`
      - [ ] `src/Greenshot/Languages/greenshot.he-IL.ini`
      - [ ] `src/Greenshot/Languages/greenshot.hu-HU.ini`
      - [ ] `src/Greenshot/Languages/greenshot.id-ID.ini`
      - [ ] `src/Greenshot/Languages/greenshot.it-IT.ini`
      - [ ] `src/Greenshot/Languages/greenshot.ja-JP.ini`
      - [ ] `src/Greenshot/Languages/greenshot.kab-DZ.ini`
      - [ ] `src/Greenshot/Languages/greenshot.ko-KR.ini`
      - [ ] `src/Greenshot/Languages/greenshot.lt-LT.ini`
      - [ ] `src/Greenshot/Languages/greenshot.lv-LV.ini`
      - [ ] `src/Greenshot/Languages/greenshot.nl-NL.ini`
      - [ ] `src/Greenshot/Languages/greenshot.nn-NO.ini`
      - [ ] `src/Greenshot/Languages/greenshot.pl-PL.ini`
      - [ ] `src/Greenshot/Languages/greenshot.pt-BR.ini`
      - [ ] `src/Greenshot/Languages/greenshot.pt-PT.ini`
      - [ ] `src/Greenshot/Languages/greenshot.ro-RO.ini`
      - [ ] `src/Greenshot/Languages/greenshot.ru-RU.ini`
      - [ ] `src/Greenshot/Languages/greenshot.sk-SK.ini`
      - [ ] `src/Greenshot/Languages/greenshot.sl-SI.ini`
      - [ ] `src/Greenshot/Languages/greenshot.sr-RS.ini`
      - [ ] `src/Greenshot/Languages/greenshot.sv-SE.ini`
      - [ ] `src/Greenshot/Languages/greenshot.tr-TR.ini`
      - [ ] `src/Greenshot/Languages/greenshot.uk-UA.ini`
      - [ ] `src/Greenshot/Languages/greenshot.va-VA.ini`
      - [ ] `src/Greenshot/Languages/greenshot.vi-VN.ini`
      - [ ] `src/Greenshot/Languages/greenshot.zh-CN.ini`
      - [ ] `src/Greenshot/Languages/greenshot.zh-TW.ini`
      - [ ] `src/Greenshot/Languages/help-ar-SY.html`
      - [ ] `src/Greenshot/Languages/help-ca-CA.html`
      - [ ] `src/Greenshot/Languages/help-cs-CZ.html`
      - [ ] `src/Greenshot/Languages/help-da-DK.html`
      - [ ] `src/Greenshot/Languages/help-de-DE.html`
      - [ ] `src/Greenshot/Languages/help-de-x-franconia.html`
      - [ ] `src/Greenshot/Languages/help-el-GR.html`
      - [ ] `src/Greenshot/Languages/help-en-US.html`
      - [ ] `src/Greenshot/Languages/help-es-ES.html`
      - [ ] `src/Greenshot/Languages/help-et-EE.html`
      - [ ] `src/Greenshot/Languages/help-fa-IR.html`
      - [ ] `src/Greenshot/Languages/help-fi-FI.html`
      - [ ] `src/Greenshot/Languages/help-fr-FR.html`
      - [ ] `src/Greenshot/Languages/help-fr-QC.html`
      - [ ] `src/Greenshot/Languages/help-he-IL.html`
      - [ ] `src/Greenshot/Languages/help-hu-HU.html`
      - [ ] `src/Greenshot/Languages/help-id-ID.html`
      - [ ] `src/Greenshot/Languages/help-it-IT.html`
      - [ ] `src/Greenshot/Languages/help-ja-JP.html`
      - [ ] `src/Greenshot/Languages/help-kab-DZ.html`
      - [ ] `src/Greenshot/Languages/help-ko-KR.html`
      - [ ] `src/Greenshot/Languages/help-lt-LT.html`
      - [ ] `src/Greenshot/Languages/help-lv-LV.html`
      - [ ] `src/Greenshot/Languages/help-nl-NL.html`
      - [ ] `src/Greenshot/Languages/help-nn-NO.html`
      - [ ] `src/Greenshot/Languages/help-pl-PL.html`
      - [ ] `src/Greenshot/Languages/help-pt-BR.html`
      - [ ] `src/Greenshot/Languages/help-pt-PT.html`
      - [ ] `src/Greenshot/Languages/help-ro-RO.html`
      - [ ] `src/Greenshot/Languages/help-ru-RU.html`
      - [ ] `src/Greenshot/Languages/help-sk-SK.html`
      - [ ] `src/Greenshot/Languages/help-sl-SI.html`
      - [ ] `src/Greenshot/Languages/help-sr-RS.html`
      - [ ] `src/Greenshot/Languages/help-sv-SE.html`
      - [ ] `src/Greenshot/Languages/help-tr-TR.html`
      - [ ] `src/Greenshot/Languages/help-uk-UA.html`
      - [ ] `src/Greenshot/Languages/help-va-VA.html`
      - [ ] `src/Greenshot/Languages/help-vi-VN.html`
      - [ ] `src/Greenshot/Languages/help-zh-CN.html`
      - [ ] `src/Greenshot/Languages/help-zh-TW.html`
      - 📁 `src/Greenshot/Languages/installer/`
        - [ ] `src/Greenshot/Languages/installer/language-installer-de-DE.xml`
        - [ ] `src/Greenshot/Languages/installer/language-installer-en-US.xml`
        - [ ] `src/Greenshot/Languages/installer/language-installer-es-ES.xml`
        - [ ] `src/Greenshot/Languages/installer/language-installer-fi-FI.xml`
        - [ ] `src/Greenshot/Languages/installer/language-installer-fr-FR.xml`
        - [ ] `src/Greenshot/Languages/installer/language-installer-it-IT.xml`
        - [ ] `src/Greenshot/Languages/installer/language-installer-ja-JP.xml`
        - [ ] `src/Greenshot/Languages/installer/language-installer-lv-LV.xml`
        - [ ] `src/Greenshot/Languages/installer/language-installer-nl-NL.xml`
        - [ ] `src/Greenshot/Languages/installer/language-installer-nn-NO.xml`
        - [ ] `src/Greenshot/Languages/installer/language-installer-sr-RS.xml`
        - [ ] `src/Greenshot/Languages/installer/language-installer-sv-SE.xml`
        - [ ] `src/Greenshot/Languages/installer/language-installer-tr-TR.xml`
        - [ ] `src/Greenshot/Languages/installer/language-installer-uk-UA.xml`
        - [ ] `src/Greenshot/Languages/installer/language-installer-zh-CN.xml`
        - [ ] `src/Greenshot/Languages/installer/language-installer-zh-TW.xml`
      - 📁 `src/Greenshot/Languages/website/`
        - [ ] `src/Greenshot/Languages/website/language-website-de-DE.xml`
        - [ ] `src/Greenshot/Languages/website/language-website-en-US.xml`
        - [ ] `src/Greenshot/Languages/website/language-website-es-ES.xml`
        - [ ] `src/Greenshot/Languages/website/language-website-fr-FR.xml`
        - [ ] `src/Greenshot/Languages/website/language-website-it-IT.xml`
        - [ ] `src/Greenshot/Languages/website/language-website-lv-LV.xml`
        - [ ] `src/Greenshot/Languages/website/language-website-nn-NO.xml`
        - [ ] `src/Greenshot/Languages/website/language-website-pt-BR.xml`
        - [ ] `src/Greenshot/Languages/website/language-website-sv-SE.xml`
        - [ ] `src/Greenshot/Languages/website/language-website-uk-UA.xml`
        - [ ] `src/Greenshot/Languages/website/language-website-zh-TW.xml`
    - [ ] `src/Greenshot/log4net-debug.xml`
    - [ ] `src/Greenshot/log4net-portable.xml`
    - [x] `src/Greenshot/log4net-release.xml`
    - [ ] `src/Greenshot/log4net-zip.xml`
    - 📁 `src/Greenshot/Native/`
      - [ ] `src/Greenshot/Native/DataTransferManagerHelper.cs`
      - [ ] `src/Greenshot/Native/IDataTransferManagerInterOp.cs`
      - 📁 `src/Greenshot/Native/Internal/`
        - [ ] `src/Greenshot/Native/Internal/MemoryRandomAccessStream.cs`
        - [ ] `src/Greenshot/Native/Internal/ShareInfo.cs`
      - [x] `src/Greenshot/Native/OcrEngineSelector.cs`
      - [ ] `src/Greenshot/Native/ToastNotificationService.cs`
      - [x] `src/Greenshot/Native/Win10OcrProvider.cs`
    - 📁 `src/Greenshot/Notifications/`
      - [ ] `src/Greenshot/Notifications/NotificationButtons.cs`
      - [x] `src/Greenshot/Notifications/NotificationCaptures.cs`
      - [ ] `src/Greenshot/Notifications/NotificationIcons.cs`
      - [x] `src/Greenshot/Notifications/NotificationRecipes.cs`
    - 📁 `src/Greenshot/Plugins/`
      - [x] `src/Greenshot/Plugins/PluginHelper.cs`
      - [x] `src/Greenshot/Plugins/PluginSignatureGate.cs`
      - 📁 `src/Greenshot/Plugins/ViewModels/`
        - [ ] `src/Greenshot/Plugins/ViewModels/PluginViewModel.cs`
      - 📁 `src/Greenshot/Plugins/Views/`
        - [ ] `src/Greenshot/Plugins/Views/PluginsSettingsPage.xaml`
        - [ ] `src/Greenshot/Plugins/Views/PluginsSettingsPage.xaml.cs`
    - 📁 `src/Greenshot/Policies/`
      - [ ] `src/Greenshot/Policies/PoliciesSectionViewModel.cs`
      - [ ] `src/Greenshot/Policies/PoliciesView.xaml`
      - [ ] `src/Greenshot/Policies/PoliciesView.xaml.cs`
      - [ ] `src/Greenshot/Policies/PolicyTemplates.cs`
    - 📁 `src/Greenshot/Recipes/`
      - 📁 `src/Greenshot/Recipes/Approval/`
        - [ ] `src/Greenshot/Recipes/Approval/ApprovalResult.cs`
        - [x] `src/Greenshot/Recipes/Approval/RecipeApprovalMode.cs`
        - [x] `src/Greenshot/Recipes/Approval/RecipeApprovalPolicy.cs`
        - [ ] `src/Greenshot/Recipes/Approval/RecipeApprovalRequest.cs`
        - [x] `src/Greenshot/Recipes/Approval/RecipeEditApproval.cs`
        - [ ] `src/Greenshot/Recipes/Approval/RecipeTrustRecord.cs`
        - [x] `src/Greenshot/Recipes/Approval/RecipeTrustStore.cs`
      - [x] `src/Greenshot/Recipes/BuiltInExtensions.cs`
      - 📁 `src/Greenshot/Recipes/Catalog/`
        - [x] `src/Greenshot/Recipes/Catalog/RecipeCatalogClient.cs`
        - [ ] `src/Greenshot/Recipes/Catalog/RecipeCatalogIndex.cs`
        - [x] `src/Greenshot/Recipes/Catalog/RecipeCatalogInstaller.cs`
        - [x] `src/Greenshot/Recipes/Catalog/RecipeCatalogService.cs`
        - [x] `src/Greenshot/Recipes/Catalog/RecipeCatalogSignature.cs`
      - 📁 `src/Greenshot/Recipes/Pipeline/`
        - [x] `src/Greenshot/Recipes/Pipeline/CaptureFlowRunner.cs`
        - [x] `src/Greenshot/Recipes/Pipeline/CapturePipeline.cs`
        - [x] `src/Greenshot/Recipes/Pipeline/DagExecutionEngine.cs`
        - [x] `src/Greenshot/Recipes/Pipeline/DestinationDispatcher.cs`
        - [ ] `src/Greenshot/Recipes/Pipeline/ExportNotification.cs`
        - [ ] `src/Greenshot/Recipes/Pipeline/IDestinationDispatcher.cs`
      - [x] `src/Greenshot/Recipes/RecipeDescriber.cs`
      - [ ] `src/Greenshot/Recipes/RecipeHotkey.cs`
      - [x] `src/Greenshot/Recipes/RecipeManager.cs`
      - [x] `src/Greenshot/Recipes/RecipeManager.ExtensionFiles.cs`
      - [ ] `src/Greenshot/Recipes/RecipeManager.Light.cs`
      - [x] `src/Greenshot/Recipes/RecipeManager.RecipeFiles.cs`
      - 📁 `src/Greenshot/Recipes/Steps/`
        - [ ] `src/Greenshot/Recipes/Steps/CaptureCountdown.cs`
        - [ ] `src/Greenshot/Recipes/Steps/ConditionalStep.cs`
        - [ ] `src/Greenshot/Recipes/Steps/DelayStep.cs`
        - [x] `src/Greenshot/Recipes/Steps/DestinationExportStep.cs`
        - [ ] `src/Greenshot/Recipes/Steps/DrawableStep.cs`
        - [x] `src/Greenshot/Recipes/Steps/DynamicDestinationStep.cs`
        - [ ] `src/Greenshot/Recipes/Steps/EffectCaptureStep.cs`
        - [ ] `src/Greenshot/Recipes/Steps/ImmediateFeedbackStep.cs`
        - [ ] `src/Greenshot/Recipes/Steps/InteractiveSelectionStep.cs`
        - [ ] `src/Greenshot/Recipes/Steps/NotificationStep.cs`
        - [x] `src/Greenshot/Recipes/Steps/OcrStep.cs`
        - [ ] `src/Greenshot/Recipes/Steps/OpenWindowStep.cs`
        - [ ] `src/Greenshot/Recipes/Steps/RecordVideoRecipeStep.cs`
        - [ ] `src/Greenshot/Recipes/Steps/SetMetadataStep.cs`
        - [ ] `src/Greenshot/Recipes/Steps/SetVariableStep.cs`
        - [ ] `src/Greenshot/Recipes/Steps/ShowInExplorerStep.cs`
        - [ ] `src/Greenshot/Recipes/Steps/SlotStep.cs`
        - [x] `src/Greenshot/Recipes/Steps/SourceAcquisitionStep.cs`
        - [ ] `src/Greenshot/Recipes/Steps/StderrStep.cs`
        - [ ] `src/Greenshot/Recipes/Steps/StdoutStep.cs`
        - [ ] `src/Greenshot/Recipes/Steps/TextEffectStep.cs`
        - [x] `src/Greenshot/Recipes/Steps/UserPromptStep.cs`
      - [x] `src/Greenshot/Recipes/TrayClickRecipes.cs`
      - 📁 `src/Greenshot/Recipes/Triggers/`
        - [x] `src/Greenshot/Recipes/Triggers/ClipboardTrigger.cs`
        - [ ] `src/Greenshot/Recipes/Triggers/ContextMenuTrigger.cs`
        - [ ] `src/Greenshot/Recipes/Triggers/EditorTrigger.cs`
        - [ ] `src/Greenshot/Recipes/Triggers/HotkeyTrigger.cs`
        - [ ] `src/Greenshot/Recipes/Triggers/ManualTrigger.cs`
        - [x] `src/Greenshot/Recipes/Triggers/TriggerManager.cs`
      - 📁 `src/Greenshot/Recipes/ViewModels/`
        - [ ] `src/Greenshot/Recipes/ViewModels/ApprovalSwitchViewModel.cs`
        - [ ] `src/Greenshot/Recipes/ViewModels/DelayCountdownViewModel.cs`
        - [ ] `src/Greenshot/Recipes/ViewModels/DestinationTileViewModel.cs`
        - [ ] `src/Greenshot/Recipes/ViewModels/GateApprovalViewModel.cs`
        - [ ] `src/Greenshot/Recipes/ViewModels/PromptButtonViewModel.cs`
        - [ ] `src/Greenshot/Recipes/ViewModels/RecipeValidationErrorViewModel.cs`
        - [ ] `src/Greenshot/Recipes/ViewModels/StepLineViewModel.cs`
        - [ ] `src/Greenshot/Recipes/ViewModels/TriggerApprovalViewModel.cs`
        - [ ] `src/Greenshot/Recipes/ViewModels/TriggerBadgeViewModel.cs`
      - 📁 `src/Greenshot/Recipes/Views/`
        - [ ] `src/Greenshot/Recipes/Views/DelayCountdownWindow.xaml`
        - [ ] `src/Greenshot/Recipes/Views/DelayCountdownWindow.xaml.cs`
        - [ ] `src/Greenshot/Recipes/Views/DynamicDestinationWindow.xaml`
        - [x] `src/Greenshot/Recipes/Views/DynamicDestinationWindow.xaml.cs`
        - [ ] `src/Greenshot/Recipes/Views/EditableCapture.cs`
        - [ ] `src/Greenshot/Recipes/Views/RecipeApprovalWindow.xaml`
        - [x] `src/Greenshot/Recipes/Views/RecipeApprovalWindow.xaml.cs`
        - [ ] `src/Greenshot/Recipes/Views/RecipeExtensionScopeWindow.xaml`
        - [ ] `src/Greenshot/Recipes/Views/RecipeExtensionScopeWindow.xaml.cs`
        - [ ] `src/Greenshot/Recipes/Views/RecipeOptionsView.xaml`
        - [ ] `src/Greenshot/Recipes/Views/RecipeOptionsView.xaml.cs`
        - [ ] `src/Greenshot/Recipes/Views/RecipeUserPromptWindow.xaml`
        - [ ] `src/Greenshot/Recipes/Views/RecipeUserPromptWindow.xaml.cs`
    - 📁 `src/Greenshot/Resources/`
      - 📁 `src/Greenshot/Resources/Tray/`
        - [ ] `src/Greenshot/Resources/Tray/contextmenu_capturearea.Image.png`
        - [ ] `src/Greenshot/Resources/Tray/contextmenu_captureclipboard.Image.png`
        - [ ] `src/Greenshot/Resources/Tray/contextmenu_capturefullscreen.Image.png`
        - [ ] `src/Greenshot/Resources/Tray/contextmenu_capturelastregion.Image.png`
        - [ ] `src/Greenshot/Resources/Tray/contextmenu_capturewindow.Image.png`
        - [ ] `src/Greenshot/Resources/Tray/contextmenu_donate.Image.png`
        - [ ] `src/Greenshot/Resources/Tray/contextmenu_exit.Image.png`
        - [ ] `src/Greenshot/Resources/Tray/contextmenu_help.Image.png`
        - [ ] `src/Greenshot/Resources/Tray/contextmenu_openfile.Image.png`
        - [ ] `src/Greenshot/Resources/Tray/contextmenu_present.Image.png`
        - [ ] `src/Greenshot/Resources/Tray/contextmenu_settings.Image.png`
    - 📁 `src/Greenshot/SelfService/`
      - 📁 `src/Greenshot/SelfService/Imgur/`
        - [x] `src/Greenshot/SelfService/Imgur/IImgurConfiguration.cs`
        - [x] `src/Greenshot/SelfService/Imgur/ImgurApi.cs`
      - [ ] `src/Greenshot/SelfService/LogSearch.cs`
      - [ ] `src/Greenshot/SelfService/LogViewerAppender.cs`
      - [ ] `src/Greenshot/SelfService/OutputPathCheck.cs`
      - 📁 `src/Greenshot/SelfService/ViewModels/`
        - [ ] `src/Greenshot/SelfService/ViewModels/ChecksumSectionViewModel.cs`
        - [ ] `src/Greenshot/SelfService/ViewModels/ClipboardSectionViewModel.cs`
        - [ ] `src/Greenshot/SelfService/ViewModels/FileInfoSectionViewModel.cs`
        - [ ] `src/Greenshot/SelfService/ViewModels/HotkeySectionViewModel.cs`
        - [x] `src/Greenshot/SelfService/ViewModels/ImgurSectionViewModel.cs`
        - [x] `src/Greenshot/SelfService/ViewModels/ImgurUploadViewModel.cs`
        - [ ] `src/Greenshot/SelfService/ViewModels/IntegrationDebugSectionViewModel.cs`
        - [ ] `src/Greenshot/SelfService/ViewModels/OutputPathCheckRow.cs`
        - [ ] `src/Greenshot/SelfService/ViewModels/SelfServiceSectionViewModel.cs`
        - [ ] `src/Greenshot/SelfService/ViewModels/SelfServiceViewModel.cs`
        - [ ] `src/Greenshot/SelfService/ViewModels/SetupSectionViewModel.cs`
        - [x] `src/Greenshot/SelfService/ViewModels/SystemInfoSectionViewModel.cs`
      - 📁 `src/Greenshot/SelfService/Views/`
        - [x] `src/Greenshot/SelfService/Views/ImgurUploadsView.xaml`
        - [x] `src/Greenshot/SelfService/Views/ImgurUploadsView.xaml.cs`
        - [ ] `src/Greenshot/SelfService/Views/LogViewerWindow.xaml`
        - [ ] `src/Greenshot/SelfService/Views/LogViewerWindow.xaml.cs`
        - [ ] `src/Greenshot/SelfService/Views/SelfServiceWindow.xaml`
        - [ ] `src/Greenshot/SelfService/Views/SelfServiceWindow.xaml.cs`
    - 📁 `src/Greenshot/Settings/`
      - [ ] `src/Greenshot/Settings/QuickSettings.cs`
      - [ ] `src/Greenshot/Settings/RecipeOptionColors.cs`
      - 📁 `src/Greenshot/Settings/ViewModels/`
        - [ ] `src/Greenshot/Settings/ViewModels/ClipboardFormatViewModel.cs`
        - [ ] `src/Greenshot/Settings/ViewModels/DestinationViewModel.cs`
        - [ ] `src/Greenshot/Settings/ViewModels/ImageFormatViewModel.cs`
        - [ ] `src/Greenshot/Settings/ViewModels/MemoryProfileOption.cs`
        - [ ] `src/Greenshot/Settings/ViewModels/QuickSettingGroupViewModel.cs`
        - [ ] `src/Greenshot/Settings/ViewModels/QuickSettingsViewModel.cs`
        - [ ] `src/Greenshot/Settings/ViewModels/QuickSettingViewModel.cs`
        - [ ] `src/Greenshot/Settings/ViewModels/RecipeChangeViewModel.cs`
        - [ ] `src/Greenshot/Settings/ViewModels/RecipeOptionGroupViewModel.cs`
        - [ ] `src/Greenshot/Settings/ViewModels/RecipeOptionViewModel.cs`
        - [ ] `src/Greenshot/Settings/ViewModels/RecipeScopeViewModel.cs`
        - [x] `src/Greenshot/Settings/ViewModels/SettingsViewModel.AiTools.cs`
        - [x] `src/Greenshot/Settings/ViewModels/SettingsViewModel.cs`
        - [x] `src/Greenshot/Settings/ViewModels/SettingsViewModel.ExportMetadata.cs`
        - [ ] `src/Greenshot/Settings/ViewModels/SettingsViewModel.FixedCapture.cs`
        - [ ] `src/Greenshot/Settings/ViewModels/SettingsViewModel.Hotkeys.cs`
        - [ ] `src/Greenshot/Settings/ViewModels/SettingsViewModel.Memory.cs`
        - [ ] `src/Greenshot/Settings/ViewModels/SettingsViewModel.Notifications.cs`
        - [ ] `src/Greenshot/Settings/ViewModels/SettingsViewModel.Ocr.cs`
        - [x] `src/Greenshot/Settings/ViewModels/SettingsViewModel.Plugins.cs`
        - [ ] `src/Greenshot/Settings/ViewModels/SettingsViewModel.RecipeOptions.cs`
        - [ ] `src/Greenshot/Settings/ViewModels/SettingsViewModel.Restrictions.cs`
        - [ ] `src/Greenshot/Settings/ViewModels/SettingsViewModel.Theme.cs`
        - [ ] `src/Greenshot/Settings/ViewModels/SettingsViewModel.TrayIcon.cs`
        - [x] `src/Greenshot/Settings/ViewModels/SettingsViewModel.Updates.cs`
        - [ ] `src/Greenshot/Settings/ViewModels/ThemeChoice.cs`
      - 📁 `src/Greenshot/Settings/Views/`
        - [ ] `src/Greenshot/Settings/Views/AdministratorSettingsWindow.xaml`
        - [ ] `src/Greenshot/Settings/Views/AdministratorSettingsWindow.xaml.cs`
        - [ ] `src/Greenshot/Settings/Views/QuickSettingsWindow.xaml`
        - [ ] `src/Greenshot/Settings/Views/QuickSettingsWindow.xaml.cs`
        - [ ] `src/Greenshot/Settings/Views/SettingsWindow.xaml`
        - [x] `src/Greenshot/Settings/Views/SettingsWindow.xaml.cs`
    - 📁 `src/Greenshot/Shell/`
      - [x] `src/Greenshot/Shell/GreenshotApplication.cs`
      - [x] `src/Greenshot/Shell/GreenshotShell.cs`
      - [ ] `src/Greenshot/Shell/NotificationServiceFactory.cs`
      - [ ] `src/Greenshot/Shell/TrayActions.cs`
      - [ ] `src/Greenshot/Shell/TrayIcon.cs`
      - [ ] `src/Greenshot/Shell/TrayMenu.cs`
      - [ ] `src/Greenshot/Shell/TrayNotificationService.cs`
    - 📁 `src/Greenshot/sounds/`
      - [ ] `src/Greenshot/sounds/camera.wav`
    - 📁 `src/Greenshot/Viewer/`
      - [ ] `src/Greenshot/Viewer/IViewerConfiguration.cs`
      - [ ] `src/Greenshot/Viewer/ViewerConfigurationImpl.cs`
      - [ ] `src/Greenshot/Viewer/ViewerDestination.cs`
      - 📁 `src/Greenshot/Viewer/ViewModels/`
        - [ ] `src/Greenshot/Viewer/ViewModels/ViewerViewModel.cs`
      - 📁 `src/Greenshot/Viewer/Views/`
        - [ ] `src/Greenshot/Viewer/Views/ViewerWindow.xaml`
        - [ ] `src/Greenshot/Viewer/Views/ViewerWindow.xaml.cs`
    - 📁 `src/Greenshot/ViewModels/`
      - [x] `src/Greenshot/ViewModels/BugReportViewModel.cs`
      - [ ] `src/Greenshot/ViewModels/RunningInstanceViewModel.cs`
      - [ ] `src/Greenshot/ViewModels/WelcomeHotkeyViewModel.cs`
    - 📁 `src/Greenshot/Views/`
      - [ ] `src/Greenshot/Views/AboutWindow.xaml`
      - [ ] `src/Greenshot/Views/AboutWindow.xaml.cs`
      - [ ] `src/Greenshot/Views/AnimatedLogo.xaml`
      - [ ] `src/Greenshot/Views/AnimatedLogo.xaml.cs`
      - [x] `src/Greenshot/Views/BugReportWindow.xaml`
      - [x] `src/Greenshot/Views/BugReportWindow.xaml.cs`
      - [ ] `src/Greenshot/Views/ErrorDetailsWindow.xaml`
      - [x] `src/Greenshot/Views/ErrorDetailsWindow.xaml.cs`
      - [ ] `src/Greenshot/Views/InstanceRunningWindow.xaml`
      - [ ] `src/Greenshot/Views/InstanceRunningWindow.xaml.cs`
      - [ ] `src/Greenshot/Views/PrintOptionsWindow.xaml`
      - [ ] `src/Greenshot/Views/PrintOptionsWindow.xaml.cs`
      - [x] `src/Greenshot/Views/ShareHostWindow.cs`
      - [ ] `src/Greenshot/Views/WelcomeWindow.xaml`
      - [ ] `src/Greenshot/Views/WelcomeWindow.xaml.cs`
  - 📁 `src/Greenshot-Installer/`
    - 📁 `src/Greenshot-Installer/additional_files/`
      - [x] `src/Greenshot-Installer/additional_files/autostart.inf`
      - [ ] `src/Greenshot-Installer/additional_files/gpl-3.0.rtf`
      - [ ] `src/Greenshot-Installer/additional_files/installer.txt`
      - [ ] `src/Greenshot-Installer/additional_files/license.txt`
      - [x] `src/Greenshot-Installer/additional_files/org.greenshot.proxy-firefox.json`
      - [x] `src/Greenshot-Installer/additional_files/org.greenshot.proxy.json`
      - [ ] `src/Greenshot-Installer/additional_files/readme.txt`
    - [ ] `src/Greenshot-Installer/Greenshot-Installer.csproj`
    - 📁 `src/Greenshot-Installer/includes/`
      - [x] `src/Greenshot-Installer/includes/browser-extension.iss`
      - [x] `src/Greenshot-Installer/includes/cleanup.iss`
      - [x] `src/Greenshot-Installer/includes/code.iss`
      - [x] `src/Greenshot-Installer/includes/core-files.iss`
      - [x] `src/Greenshot-Installer/includes/defines.iss`
      - [x] `src/Greenshot-Installer/includes/languages.iss`
      - 📁 `src/Greenshot-Installer/includes/plugins/`
        - [x] `src/Greenshot-Installer/includes/plugins/all-plugins.iss`
        - [x] `src/Greenshot-Installer/includes/plugins/atlassian.iss`
        - [x] `src/Greenshot-Installer/includes/plugins/box.iss`
        - [x] `src/Greenshot-Installer/includes/plugins/collage.iss`
        - [x] `src/Greenshot-Installer/includes/plugins/customuploader.iss`
        - [x] `src/Greenshot-Installer/includes/plugins/dropbox.iss`
        - [x] `src/Greenshot-Installer/includes/plugins/externalcommand.iss`
        - [x] `src/Greenshot-Installer/includes/plugins/greenboard.iss`
        - [x] `src/Greenshot-Installer/includes/plugins/office.iss`
        - [x] `src/Greenshot-Installer/includes/plugins/pdf.iss`
        - [x] `src/Greenshot-Installer/includes/plugins/rapidocr.iss`
        - [x] `src/Greenshot-Installer/includes/plugins/recipeeditor.iss`
        - [x] `src/Greenshot-Installer/includes/plugins/stamps.iss`
        - [x] `src/Greenshot-Installer/includes/plugins/zxing.iss`
      - [x] `src/Greenshot-Installer/includes/setup-header.iss`
      - [x] `src/Greenshot-Installer/includes/tasks-icons-reg.iss`
      - [x] `src/Greenshot-Installer/includes/types.iss`
      - [x] `src/Greenshot-Installer/includes/url-protocol.iss`
    - [ ] `src/Greenshot-Installer/installer-large.bmp`
    - [ ] `src/Greenshot-Installer/installer-small.bmp`
    - 📁 `src/Greenshot-Installer/Languages/`
      - [ ] `src/Greenshot-Installer/Languages/Afrikaans.isl`
      - [ ] `src/Greenshot-Installer/Languages/Albanian.isl`
      - [ ] `src/Greenshot-Installer/Languages/Arabic.isl`
      - [ ] `src/Greenshot-Installer/Languages/Armenian.isl`
      - [ ] `src/Greenshot-Installer/Languages/Asturian.isl`
      - [ ] `src/Greenshot-Installer/Languages/Basque.isl`
      - [ ] `src/Greenshot-Installer/Languages/Belarusian.isl`
      - [ ] `src/Greenshot-Installer/Languages/Bengali.islu`
      - [ ] `src/Greenshot-Installer/Languages/Bosnian.isl`
      - [ ] `src/Greenshot-Installer/Languages/BrazilianPortuguese.isl`
      - [ ] `src/Greenshot-Installer/Languages/Bulgarian.isl`
      - [ ] `src/Greenshot-Installer/Languages/Catalan.isl`
      - [ ] `src/Greenshot-Installer/Languages/ChineseSimplified.isl`
      - [ ] `src/Greenshot-Installer/Languages/ChineseTraditional.isl`
      - [ ] `src/Greenshot-Installer/Languages/Corsican.isl`
      - [ ] `src/Greenshot-Installer/Languages/Croatian.isl`
      - [ ] `src/Greenshot-Installer/Languages/Czech.isl`
      - [ ] `src/Greenshot-Installer/Languages/Danish.isl`
      - [ ] `src/Greenshot-Installer/Languages/Dutch.isl`
      - [ ] `src/Greenshot-Installer/Languages/EnglishBritish.isl`
      - [ ] `src/Greenshot-Installer/Languages/Esperanto.isl`
      - [ ] `src/Greenshot-Installer/Languages/Estonian.isl`
      - [ ] `src/Greenshot-Installer/Languages/Farsi.isl`
      - [ ] `src/Greenshot-Installer/Languages/Finnish.isl`
      - [ ] `src/Greenshot-Installer/Languages/French.isl`
      - [ ] `src/Greenshot-Installer/Languages/Galician.isl`
      - [ ] `src/Greenshot-Installer/Languages/Georgian.isl`
      - [ ] `src/Greenshot-Installer/Languages/Georgian.islu`
      - [ ] `src/Greenshot-Installer/Languages/German.isl`
      - [ ] `src/Greenshot-Installer/Languages/Greek.isl`
      - [ ] `src/Greenshot-Installer/Languages/Hebrew.isl`
      - [ ] `src/Greenshot-Installer/Languages/Hindi.islu`
      - [ ] `src/Greenshot-Installer/Languages/Hungarian.isl`
      - [ ] `src/Greenshot-Installer/Languages/Icelandic.isl`
      - [ ] `src/Greenshot-Installer/Languages/Indonesian.isl`
      - [ ] `src/Greenshot-Installer/Languages/Italian.isl`
      - [ ] `src/Greenshot-Installer/Languages/Japanese.isl`
      - [ ] `src/Greenshot-Installer/Languages/Kazakh.islu`
      - [ ] `src/Greenshot-Installer/Languages/Korean.isl`
      - [ ] `src/Greenshot-Installer/Languages/Kurdish.isl`
      - [ ] `src/Greenshot-Installer/Languages/Latvian.isl`
      - [ ] `src/Greenshot-Installer/Languages/Ligurian.isl`
      - [ ] `src/Greenshot-Installer/Languages/Lithuanian.isl`
      - [ ] `src/Greenshot-Installer/Languages/Luxemburgish.isl`
      - [ ] `src/Greenshot-Installer/Languages/Macedonian.isl`
      - [ ] `src/Greenshot-Installer/Languages/Malaysian.isl`
      - [ ] `src/Greenshot-Installer/Languages/Marathi.islu`
      - [ ] `src/Greenshot-Installer/Languages/Mongolian.isl`
      - [ ] `src/Greenshot-Installer/Languages/Montenegrian.isl`
      - [ ] `src/Greenshot-Installer/Languages/Montenegrin.isl`
      - [ ] `src/Greenshot-Installer/Languages/Nepali.islu`
      - [ ] `src/Greenshot-Installer/Languages/Norwegian.isl`
      - [ ] `src/Greenshot-Installer/Languages/NorwegianNynorsk.isl`
      - [ ] `src/Greenshot-Installer/Languages/Occitan.isl`
      - [ ] `src/Greenshot-Installer/Languages/Polish.isl`
      - [ ] `src/Greenshot-Installer/Languages/Portuguese.isl`
      - [ ] `src/Greenshot-Installer/Languages/Romanian.isl`
      - [ ] `src/Greenshot-Installer/Languages/Russian.isl`
      - [ ] `src/Greenshot-Installer/Languages/ScottishGaelic.isl`
      - [ ] `src/Greenshot-Installer/Languages/SerbianCyrillic.isl`
      - [ ] `src/Greenshot-Installer/Languages/SerbianLatin.isl`
      - [ ] `src/Greenshot-Installer/Languages/Sinhala.islu`
      - [ ] `src/Greenshot-Installer/Languages/Slovak.isl`
      - [ ] `src/Greenshot-Installer/Languages/Slovenian.isl`
      - [ ] `src/Greenshot-Installer/Languages/Spanish.isl`
      - [ ] `src/Greenshot-Installer/Languages/Tatar.isl`
      - [ ] `src/Greenshot-Installer/Languages/Thai.isl`
      - [ ] `src/Greenshot-Installer/Languages/Turkish.isl`
      - [ ] `src/Greenshot-Installer/Languages/Ukrainian.isl`
      - [ ] `src/Greenshot-Installer/Languages/Urdu.isl`
      - [ ] `src/Greenshot-Installer/Languages/Uyghur.islu`
      - [ ] `src/Greenshot-Installer/Languages/Uzbek.isl`
      - [ ] `src/Greenshot-Installer/Languages/Valencian.isl`
      - [ ] `src/Greenshot-Installer/Languages/Vietnamese.isl`
    - 📁 `src/Greenshot-Installer/scripts/`
      - [x] `src/Greenshot-Installer/scripts/check-core-files.ps1`
      - [ ] `src/Greenshot-Installer/scripts/create-portable-zips.ps1`
      - [x] `src/Greenshot-Installer/scripts/generate-checksums.ps1`
      - [x] `src/Greenshot-Installer/scripts/generate-sboms.ps1`
      - [ ] `src/Greenshot-Installer/scripts/lcid.iss`
      - [x] `src/Greenshot-Installer/scripts/prune-plugin-files.ps1`
      - [ ] `src/Greenshot-Installer/scripts/sign-files.ps1`
    - [x] `src/Greenshot-Installer/setup-light.iss`
    - [x] `src/Greenshot-Installer/setup.iss`
  - 📁 `src/greenshot-proxy/`
    - [x] `src/greenshot-proxy/common.h`
    - [x] `src/greenshot-proxy/crt_helpers.c`
    - [x] `src/greenshot-proxy/extension_relay.c`
    - [x] `src/greenshot-proxy/extension_relay.h`
    - [x] `src/greenshot-proxy/framing.c`
    - [x] `src/greenshot-proxy/framing.h`
    - [ ] `src/greenshot-proxy/greenshot-cli.rc`
    - [ ] `src/greenshot-proxy/greenshot-cli.vcxproj`
    - [ ] `src/greenshot-proxy/greenshot-proxy.rc`
    - [ ] `src/greenshot-proxy/greenshot-proxy.vcxproj`
    - [x] `src/greenshot-proxy/main_cli.c`
    - [x] `src/greenshot-proxy/main_proxy.c`
    - [x] `src/greenshot-proxy/pipe_utils.c`
    - [x] `src/greenshot-proxy/pipe_utils.h`
    - [x] `src/greenshot-proxy/protocol.c`
    - [x] `src/greenshot-proxy/protocol.h`
    - [x] `src/greenshot-proxy/rt.c`
    - [x] `src/greenshot-proxy/rt.h`
  - 📁 `src/Greenshot.Base/`
    - 📁 `src/Greenshot.Base/Capturing/`
      - [x] `src/Greenshot.Base/Capturing/ApplicationText.cs`
      - [ ] `src/Greenshot.Base/Capturing/CaptureDeviceAudio.cs`
      - [ ] `src/Greenshot.Base/Capturing/CaptureDeviceFormat.cs`
      - [ ] `src/Greenshot.Base/Capturing/CaptureDeviceInfo.cs`
      - [ ] `src/Greenshot.Base/Capturing/CaptureDeviceSound.cs`
      - [ ] `src/Greenshot.Base/Capturing/CaptureDeviceSource.cs`
      - [x] `src/Greenshot.Base/Capturing/GdiCaptureBackend.cs`
      - [x] `src/Greenshot.Base/Capturing/GraphicsCaptureBackend.cs`
      - [ ] `src/Greenshot.Base/Capturing/IHdrScreenCaptureBackend.cs`
      - [ ] `src/Greenshot.Base/Capturing/ILiveFrameSource.cs`
      - [ ] `src/Greenshot.Base/Capturing/IScreenCaptureBackend.cs`
      - [x] `src/Greenshot.Base/Capturing/LiveCaptureSource.cs`
      - [ ] `src/Greenshot.Base/Capturing/PictureCheck.cs`
      - [x] `src/Greenshot.Base/Capturing/ScreenCapture.cs`
      - [x] `src/Greenshot.Base/Capturing/WindowCaptureSession.cs`
      - [x] `src/Greenshot.Base/Capturing/WindowCaptureTool.cs`
    - 📁 `src/Greenshot.Base/Controls/`
      - [ ] `src/Greenshot.Base/Controls/FileDialogs.cs`
      - [ ] `src/Greenshot.Base/Controls/GreenshotForm.cs`
      - [ ] `src/Greenshot.Base/Controls/IconBinder.cs`
      - [ ] `src/Greenshot.Base/Controls/IIconDecorator.cs`
      - [ ] `src/Greenshot.Base/Controls/InteractiveUserInteraction.cs`
      - [ ] `src/Greenshot.Base/Controls/SaveImageFileDialog.cs`
    - 📁 `src/Greenshot.Base/Core/`
      - [ ] `src/Greenshot.Base/Core/AbstractProcessor.cs`
      - [ ] `src/Greenshot.Base/Core/AccessibleHelper.cs`
      - [ ] `src/Greenshot.Base/Core/AuthenticodeHelper.cs`
      - [ ] `src/Greenshot.Base/Core/BinaryStructHelper.cs`
      - [ ] `src/Greenshot.Base/Core/BitmapPixels.cs`
      - [ ] `src/Greenshot.Base/Core/Cache.cs`
      - [x] `src/Greenshot.Base/Core/Capture.cs`
      - [x] `src/Greenshot.Base/Core/CaptureDetails.cs`
      - [ ] `src/Greenshot.Base/Core/ClipboardBitmapConverter.cs`
      - [ ] `src/Greenshot.Base/Core/ClipboardException.cs`
      - [x] `src/Greenshot.Base/Core/ClipboardHelper.cs`
      - [x] `src/Greenshot.Base/Core/ClipboardService.cs`
      - [ ] `src/Greenshot.Base/Core/ConfigurationRestrictions.cs`
      - [x] `src/Greenshot.Base/Core/CoreConfigurationImpl.cs`
      - [x] `src/Greenshot.Base/Core/CredentialStore.cs`
      - [ ] `src/Greenshot.Base/Core/DestinationBase.cs`
      - [ ] `src/Greenshot.Base/Core/DestinationExportException.cs`
      - [ ] `src/Greenshot.Base/Core/DestinationHelper.cs`
      - [ ] `src/Greenshot.Base/Core/DestinationIcons.cs`
      - [ ] `src/Greenshot.Base/Core/DetectedOcrLine.cs`
      - [ ] `src/Greenshot.Base/Core/DisplayKeyAttribute.cs`
      - [ ] `src/Greenshot.Base/Core/EdgeWindowTitle.cs`
      - [ ] `src/Greenshot.Base/Core/EditionInfo.cs`
      - [ ] `src/Greenshot.Base/Core/EffectConverter.cs`
      - [ ] `src/Greenshot.Base/Core/EmbeddedResources.cs`
      - 📁 `src/Greenshot.Base/Core/Enums/`
        - [ ] `src/Greenshot.Base/Core/Enums/ClipboardFormat.cs`
        - [ ] `src/Greenshot.Base/Core/Enums/ExportMetadataField.cs`
        - [x] `src/Greenshot.Base/Core/Enums/FileExistsAction.cs`
        - [ ] `src/Greenshot.Base/Core/Enums/FixedCaptureAnchor.cs`
        - [ ] `src/Greenshot.Base/Core/Enums/FixedCaptureRemember.cs`
        - [ ] `src/Greenshot.Base/Core/Enums/ImportMode.cs`
        - [ ] `src/Greenshot.Base/Core/Enums/NotificationLevel.cs`
        - [ ] `src/Greenshot.Base/Core/Enums/TargetEditor.cs`
        - [ ] `src/Greenshot.Base/Core/Enums/UiTheme.cs`
      - [x] `src/Greenshot.Base/Core/EnvironmentInfo.cs`
      - [ ] `src/Greenshot.Base/Core/EventDelay.cs`
      - [ ] `src/Greenshot.Base/Core/ExceptionHelper.cs`
      - [ ] `src/Greenshot.Base/Core/ExplorerHelper.cs`
      - 📁 `src/Greenshot.Base/Core/Export/`
        - [x] `src/Greenshot.Base/Core/Export/DestinationExporter.cs`
        - [ ] `src/Greenshot.Base/Core/Export/ExportFiles.cs`
        - [x] `src/Greenshot.Base/Core/Export/ExportResultHandler.cs`
        - [x] `src/Greenshot.Base/Core/Export/PrivateMetadataRequest.cs`
        - [x] `src/Greenshot.Base/Core/Export/SurfaceExportSource.cs`
      - 📁 `src/Greenshot.Base/Core/FileFormat/`
        - [ ] `src/Greenshot.Base/Core/FileFormat/CoreFileFormats.cs`
        - [x] `src/Greenshot.Base/Core/FileFormat/ExportImageMetadata.cs`
        - [ ] `src/Greenshot.Base/Core/FileFormat/FileFormatDefinition.cs`
        - [ ] `src/Greenshot.Base/Core/FileFormat/FileFormatRegistry.cs`
        - [ ] `src/Greenshot.Base/Core/FileFormat/FileFormatRegistryExtensions.cs`
        - [ ] `src/Greenshot.Base/Core/FileFormat/IFileFormatRegistry.cs`
        - [ ] `src/Greenshot.Base/Core/FileFormat/ImageMetadataReader.cs`
        - [ ] `src/Greenshot.Base/Core/FileFormat/SaveableFileFormatIds.cs`
        - [ ] `src/Greenshot.Base/Core/FileFormat/WellKnownFileFormats.cs`
      - 📁 `src/Greenshot.Base/Core/FileFormatHandlers/`
        - [ ] `src/Greenshot.Base/Core/FileFormatHandlers/FileFormatHandlerExtensions.cs`
      - [ ] `src/Greenshot.Base/Core/FilenameHelper.cs`
      - [ ] `src/Greenshot.Base/Core/FileOpeners.cs`
      - [ ] `src/Greenshot.Base/Core/Fraction.cs`
      - [ ] `src/Greenshot.Base/Core/GreenshotEnvironment.cs`
      - [ ] `src/Greenshot.Base/Core/GreenshotResources.cs`
      - [ ] `src/Greenshot.Base/Core/HeadlessUserInteraction.cs`
      - [ ] `src/Greenshot.Base/Core/HotkeyManager.cs`
      - [ ] `src/Greenshot.Base/Core/HotkeySequence.cs`
      - [ ] `src/Greenshot.Base/Core/IconSizing.cs`
      - [ ] `src/Greenshot.Base/Core/IconSource.cs`
      - [x] `src/Greenshot.Base/Core/ICoreConfiguration.cs`
      - [ ] `src/Greenshot.Base/Core/IImage.cs`
      - [ ] `src/Greenshot.Base/Core/ImageFileContent.cs`
      - [ ] `src/Greenshot.Base/Core/ImageHelper.cs`
      - [x] `src/Greenshot.Base/Core/ImageIO.cs`
      - [ ] `src/Greenshot.Base/Core/ImageSharpHelper.cs`
      - [ ] `src/Greenshot.Base/Core/IniConfigHelper.cs`
      - [ ] `src/Greenshot.Base/Core/IniValueConverters.cs`
      - [ ] `src/Greenshot.Base/Core/InputState.cs`
      - [ ] `src/Greenshot.Base/Core/InterfaceUtils.cs`
      - [ ] `src/Greenshot.Base/Core/JitPrewarm.cs`
      - [ ] `src/Greenshot.Base/Core/KeyChord.cs`
      - [x] `src/Greenshot.Base/Core/LogHelper.cs`
      - [x] `src/Greenshot.Base/Core/LogSanitizer.cs`
      - [ ] `src/Greenshot.Base/Core/MemoryProfile.cs`
      - [ ] `src/Greenshot.Base/Core/MemoryProfiles.cs`
      - [ ] `src/Greenshot.Base/Core/MenuHelper.cs`
      - [ ] `src/Greenshot.Base/Core/ModifierLocation.cs`
      - [ ] `src/Greenshot.Base/Core/NumberedFileNames.cs`
      - 📁 `src/Greenshot.Base/Core/OAuth/`
        - [x] `src/Greenshot.Base/Core/OAuth/LocalJsonReceiver.cs`
        - [x] `src/Greenshot.Base/Core/OAuth/LocalServerCodeReceiver.cs`
        - [x] `src/Greenshot.Base/Core/OAuth/OAuth2AuthorizeMode.cs`
        - [x] `src/Greenshot.Base/Core/OAuth/OAuth2Helper.cs`
        - [x] `src/Greenshot.Base/Core/OAuth/OAuth2Settings.cs`
        - [ ] `src/Greenshot.Base/Core/OAuth/OAuthSignatureTypes.cs`
      - [ ] `src/Greenshot.Base/Core/ObjectExtensions.cs`
      - [ ] `src/Greenshot.Base/Core/PluginUtils.cs`
      - [ ] `src/Greenshot.Base/Core/PngOptimizer.cs`
      - [ ] `src/Greenshot.Base/Core/PolicyCategories.cs`
      - [ ] `src/Greenshot.Base/Core/PooledMemory.cs`
      - [ ] `src/Greenshot.Base/Core/QuantizerHelper.cs`
      - [ ] `src/Greenshot.Base/Core/RecyclableMemoryStreamFactory.cs`
      - [ ] `src/Greenshot.Base/Core/RegistryKeyExtensions.cs`
      - [ ] `src/Greenshot.Base/Core/ScreenPosition.cs`
      - [ ] `src/Greenshot.Base/Core/ServiceProviderExtensions.cs`
      - [ ] `src/Greenshot.Base/Core/SettingsDrafts.cs`
      - [ ] `src/Greenshot.Base/Core/SimpleServiceProvider.cs`
      - [ ] `src/Greenshot.Base/Core/SizedIconCache.cs`
      - [x] `src/Greenshot.Base/Core/StringExtensions.cs`
      - [ ] `src/Greenshot.Base/Core/UserInteraction.cs`
      - [x] `src/Greenshot.Base/Core/WindowCapture.cs`
      - [ ] `src/Greenshot.Base/Core/WindowFeature.cs`
      - [ ] `src/Greenshot.Base/Core/WindowHelper.cs`
      - [ ] `src/Greenshot.Base/Core/WindowsAppHelper.cs`
      - [x] `src/Greenshot.Base/Core/WindowsAppLauncher.cs`
      - [ ] `src/Greenshot.Base/Core/WindowsVersion.cs`
      - [ ] `src/Greenshot.Base/Core/WndProcDefaults.cs`
    - 📁 `src/Greenshot.Base/Definitions/`
      - [ ] `src/Greenshot.Base/Definitions/DefinitionApproval.cs`
      - [x] `src/Greenshot.Base/Definitions/DefinitionApprovalAtStartup.cs`
      - [ ] `src/Greenshot.Base/Definitions/DefinitionDestination.cs`
      - [ ] `src/Greenshot.Base/Definitions/DefinitionFileException.cs`
      - [x] `src/Greenshot.Base/Definitions/DefinitionFolder.cs`
      - [ ] `src/Greenshot.Base/Definitions/DefinitionIconProvider.cs`
      - [x] `src/Greenshot.Base/Definitions/DefinitionImport.cs`
      - [ ] `src/Greenshot.Base/Definitions/DefinitionListItem.cs`
      - [ ] `src/Greenshot.Base/Definitions/DefinitionStore.cs`
      - [ ] `src/Greenshot.Base/Definitions/IDefinitionKind.cs`
    - 📁 `src/Greenshot.Base/Effects/`
      - [ ] `src/Greenshot.Base/Effects/AdjustEffect.cs`
      - [ ] `src/Greenshot.Base/Effects/BlurNoise.cs`
      - [ ] `src/Greenshot.Base/Effects/BorderEffect.cs`
      - [ ] `src/Greenshot.Base/Effects/CryptoRandomBuffer.cs`
      - [ ] `src/Greenshot.Base/Effects/DropShadowEffect.cs`
      - [ ] `src/Greenshot.Base/Effects/GrayscaleEffect.cs`
      - [ ] `src/Greenshot.Base/Effects/IEffect.cs`
      - [ ] `src/Greenshot.Base/Effects/ImageEdits.cs`
      - [ ] `src/Greenshot.Base/Effects/ImageFilter.cs`
      - [ ] `src/Greenshot.Base/Effects/InvertEffect.cs`
      - [ ] `src/Greenshot.Base/Effects/MonochromeEffect.cs`
      - [ ] `src/Greenshot.Base/Effects/ReduceColorsEffect.cs`
      - [ ] `src/Greenshot.Base/Effects/RemoveTransparencyEffect.cs`
      - [ ] `src/Greenshot.Base/Effects/ResizeCanvasEffect.cs`
      - [ ] `src/Greenshot.Base/Effects/ResizeEffect.cs`
      - [ ] `src/Greenshot.Base/Effects/RotateEffect.cs`
      - [ ] `src/Greenshot.Base/Effects/TornEdgeEffect.cs`
    - 📁 `src/Greenshot.Base/Expressions/`
      - [ ] `src/Greenshot.Base/Expressions/BuiltInFunctions.cs`
      - [ ] `src/Greenshot.Base/Expressions/CoreVariables.cs`
      - [ ] `src/Greenshot.Base/Expressions/CounterStore.cs`
      - [ ] `src/Greenshot.Base/Expressions/ExpressionHelp.cs`
      - [ ] `src/Greenshot.Base/Expressions/ExpressionValues.cs`
      - [ ] `src/Greenshot.Base/Expressions/IVariableResolver.cs`
      - [ ] `src/Greenshot.Base/Expressions/LegacyTemplateConverter.cs`
      - [x] `src/Greenshot.Base/Expressions/OutputTemplates.cs`
      - [ ] `src/Greenshot.Base/Expressions/Syntax.cs`
      - [ ] `src/Greenshot.Base/Expressions/TemplatePurpose.cs`
      - [ ] `src/Greenshot.Base/Expressions/VariableDocumentation.cs`
      - [ ] `src/Greenshot.Base/Expressions/VariableProvider.cs`
      - [ ] `src/Greenshot.Base/Expressions/VariableResolver.cs`
      - [ ] `src/Greenshot.Base/Expressions/VariableScope.cs`
    - [ ] `src/Greenshot.Base/Greenshot.Base.csproj`
    - 📁 `src/Greenshot.Base/Hdr/`
      - [ ] `src/Greenshot.Base/Hdr/HdrContent.cs`
      - [ ] `src/Greenshot.Base/Hdr/HdrExport.cs`
      - [ ] `src/Greenshot.Base/Hdr/HdrImage.cs`
      - [ ] `src/Greenshot.Base/Hdr/HdrParts.cs`
      - [ ] `src/Greenshot.Base/Hdr/HdrState.cs`
      - [ ] `src/Greenshot.Base/Hdr/HdrWhiteLevelEasing.cs`
    - 📁 `src/Greenshot.Base/Help/`
      - [ ] `src/Greenshot.Base/Help/HelpFileLoader.cs`
    - 📁 `src/Greenshot.Base/Http/`
      - [x] `src/Greenshot.Base/Http/CertificateValidator.cs`
      - [x] `src/Greenshot.Base/Http/HttpContents.cs`
      - [ ] `src/Greenshot.Base/Http/HttpResult.cs`
      - [x] `src/Greenshot.Base/Http/HttpService.cs`
      - [x] `src/Greenshot.Base/Http/ImageDownloader.cs`
      - [x] `src/Greenshot.Base/Http/ServerCredentials.cs`
      - [x] `src/Greenshot.Base/Http/ServerSignIn.cs`
      - [x] `src/Greenshot.Base/Http/ServerSignInOptions.cs`
      - [ ] `src/Greenshot.Base/Http/SignInDeniedException.cs`
      - [ ] `src/Greenshot.Base/Http/SiteIcon.cs`
    - 📁 `src/Greenshot.Base/ImageSharpDrawing/`
      - [ ] `src/Greenshot.Base/ImageSharpDrawing/GdiPaths.cs`
      - [ ] `src/Greenshot.Base/ImageSharpDrawing/ImageSharpStep.cs`
      - [ ] `src/Greenshot.Base/ImageSharpDrawing/ImageSharpSteps.cs`
    - 📁 `src/Greenshot.Base/Interfaces/`
      - 📁 `src/Greenshot.Base/Interfaces/Capture/`
        - [ ] `src/Greenshot.Base/Interfaces/Capture/CaptureKeyBinding.cs`
        - [ ] `src/Greenshot.Base/Interfaces/Capture/CaptureKeyHelp.cs`
        - [ ] `src/Greenshot.Base/Interfaces/Capture/CaptureKeyRegistry.cs`
        - [ ] `src/Greenshot.Base/Interfaces/Capture/CaptureToolStyle.cs`
        - [ ] `src/Greenshot.Base/Interfaces/Capture/ICaptureOverlay.cs`
        - [ ] `src/Greenshot.Base/Interfaces/Capture/ICaptureOverlayProvider.cs`
        - [ ] `src/Greenshot.Base/Interfaces/Capture/ICaptureTool.cs`
        - [ ] `src/Greenshot.Base/Interfaces/Capture/ICaptureToolHost.cs`
        - [ ] `src/Greenshot.Base/Interfaces/Capture/ICaptureToolProvider.cs`
        - [ ] `src/Greenshot.Base/Interfaces/Capture/ISelectionCaptureTool.cs`
        - [ ] `src/Greenshot.Base/Interfaces/Capture/KeyMap.cs`
      - [ ] `src/Greenshot.Base/Interfaces/CaptureMode.cs`
      - [ ] `src/Greenshot.Base/Interfaces/DestinationDescriptor.cs`
      - 📁 `src/Greenshot.Base/Interfaces/Drawing/`
        - 📁 `src/Greenshot.Base/Interfaces/Drawing/Adorners/`
          - [ ] `src/Greenshot.Base/Interfaces/Drawing/Adorners/IAdorner.cs`
        - [ ] `src/Greenshot.Base/Interfaces/Drawing/EditStatus.cs`
        - [ ] `src/Greenshot.Base/Interfaces/Drawing/ICursorContainer.cs`
        - [ ] `src/Greenshot.Base/Interfaces/Drawing/IDrawableContainer.cs`
        - [ ] `src/Greenshot.Base/Interfaces/Drawing/IDrawableContainerList.cs`
        - [ ] `src/Greenshot.Base/Interfaces/Drawing/IEmojiContainer.cs`
        - [ ] `src/Greenshot.Base/Interfaces/Drawing/IField.cs`
        - [ ] `src/Greenshot.Base/Interfaces/Drawing/IFieldAggregator.cs`
        - [ ] `src/Greenshot.Base/Interfaces/Drawing/IFieldholder.cs`
        - [ ] `src/Greenshot.Base/Interfaces/Drawing/IHaveScaleOptions.cs`
        - [ ] `src/Greenshot.Base/Interfaces/Drawing/IHdrDrawable.cs`
        - [ ] `src/Greenshot.Base/Interfaces/Drawing/IIconContainer.cs`
        - [ ] `src/Greenshot.Base/Interfaces/Drawing/IImageContainer.cs`
        - [ ] `src/Greenshot.Base/Interfaces/Drawing/IMemento.cs`
        - [ ] `src/Greenshot.Base/Interfaces/Drawing/ITextContainer.cs`
        - [ ] `src/Greenshot.Base/Interfaces/Drawing/RenderMode.cs`
        - [ ] `src/Greenshot.Base/Interfaces/Drawing/ScaleOptions.cs`
      - [ ] `src/Greenshot.Base/Interfaces/DrawingModes.cs`
      - 📁 `src/Greenshot.Base/Interfaces/Editor/`
        - [ ] `src/Greenshot.Base/Interfaces/Editor/IEditorPanel.cs`
        - [ ] `src/Greenshot.Base/Interfaces/Editor/IEditorPanelContext.cs`
        - [ ] `src/Greenshot.Base/Interfaces/Editor/IEditorSection.cs`
      - [ ] `src/Greenshot.Base/Interfaces/ErrorDetailsRequest.cs`
      - [ ] `src/Greenshot.Base/Interfaces/ExportRequest.cs`
      - [ ] `src/Greenshot.Base/Interfaces/ExportResult.cs`
      - 📁 `src/Greenshot.Base/Interfaces/Forms/`
        - [ ] `src/Greenshot.Base/Interfaces/Forms/IEditorWindow.cs`
        - [ ] `src/Greenshot.Base/Interfaces/Forms/IImageEditor.cs`
      - [ ] `src/Greenshot.Base/Interfaces/IBitmapSourceFileFormatHandler.cs`
      - [ ] `src/Greenshot.Base/Interfaces/ICapture.cs`
      - [ ] `src/Greenshot.Base/Interfaces/ICaptureDetails.cs`
      - [ ] `src/Greenshot.Base/Interfaces/IClipboardService.cs`
      - [ ] `src/Greenshot.Base/Interfaces/IDestination.cs`
      - [ ] `src/Greenshot.Base/Interfaces/IExportSource.cs`
      - [ ] `src/Greenshot.Base/Interfaces/IFileFormatHandler.cs`
      - [ ] `src/Greenshot.Base/Interfaces/IFileOpener.cs`
      - [ ] `src/Greenshot.Base/Interfaces/IGreenshotShell.cs`
      - [ ] `src/Greenshot.Base/Interfaces/IHdrImageDecoder.cs`
      - [ ] `src/Greenshot.Base/Interfaces/IHdrImageEncoder.cs`
      - [ ] `src/Greenshot.Base/Interfaces/IIconProvider.cs`
      - [ ] `src/Greenshot.Base/Interfaces/IInsertProvider.cs`
      - [ ] `src/Greenshot.Base/Interfaces/INotificationService.cs`
      - [ ] `src/Greenshot.Base/Interfaces/INotificationServiceProvider.cs`
      - [ ] `src/Greenshot.Base/Interfaces/IProcessor.cs`
      - [ ] `src/Greenshot.Base/Interfaces/ISizedIconProvider.cs`
      - [ ] `src/Greenshot.Base/Interfaces/IStampProvider.cs`
      - [ ] `src/Greenshot.Base/Interfaces/ISurface.cs`
      - [ ] `src/Greenshot.Base/Interfaces/ITrayIcon.cs`
      - [ ] `src/Greenshot.Base/Interfaces/IUserInteraction.cs`
      - 📁 `src/Greenshot.Base/Interfaces/Ocr/`
        - [ ] `src/Greenshot.Base/Interfaces/Ocr/IOcrEngine.cs`
        - [ ] `src/Greenshot.Base/Interfaces/Ocr/IOcrProvider.cs`
        - [ ] `src/Greenshot.Base/Interfaces/Ocr/OcrLanguage.cs`
        - [ ] `src/Greenshot.Base/Interfaces/Ocr/OcrLines.cs`
        - [ ] `src/Greenshot.Base/Interfaces/Ocr/OcrParts.cs`
      - 📁 `src/Greenshot.Base/Interfaces/Plugin/`
        - [ ] `src/Greenshot.Base/Interfaces/Plugin/AssemblyPluginIdentifierAttribute.cs`
        - [ ] `src/Greenshot.Base/Interfaces/Plugin/CaptureFormHotspot.cs`
        - [ ] `src/Greenshot.Base/Interfaces/Plugin/HotKeyHandler.cs`
        - [ ] `src/Greenshot.Base/Interfaces/Plugin/IBarcodeFeature.cs`
        - [ ] `src/Greenshot.Base/Interfaces/Plugin/IDetectedFeature.cs`
        - [ ] `src/Greenshot.Base/Interfaces/Plugin/IFeatureHotspotTransformer.cs`
        - [ ] `src/Greenshot.Base/Interfaces/Plugin/IGreenshotPlugin.cs`
        - [ ] `src/Greenshot.Base/Interfaces/Plugin/IOcrLineFeature.cs`
        - [ ] `src/Greenshot.Base/Interfaces/Plugin/IPluginServices.cs`
        - [ ] `src/Greenshot.Base/Interfaces/Plugin/OcrBox.cs`
        - [ ] `src/Greenshot.Base/Interfaces/Plugin/SurfaceOutputSettings.cs`
      - [ ] `src/Greenshot.Base/Interfaces/PreviewPromptRequest.cs`
      - [ ] `src/Greenshot.Base/Interfaces/ScreenCaptureMode.cs`
      - [ ] `src/Greenshot.Base/Interfaces/SurfaceBackgroundColorEventArgs.cs`
      - [ ] `src/Greenshot.Base/Interfaces/SurfaceBackgroundColorEventHandler.cs`
      - [ ] `src/Greenshot.Base/Interfaces/SurfaceDrawingModeEventArgs.cs`
      - [ ] `src/Greenshot.Base/Interfaces/SurfaceDrawingModeEventHandler.cs`
      - [ ] `src/Greenshot.Base/Interfaces/SurfaceElementEventArgs.cs`
      - [ ] `src/Greenshot.Base/Interfaces/SurfaceElementEventHandler.cs`
      - [ ] `src/Greenshot.Base/Interfaces/SurfaceExpandedEventHandler.cs`
      - [ ] `src/Greenshot.Base/Interfaces/SurfaceForegroundColorEventArgs.cs`
      - [ ] `src/Greenshot.Base/Interfaces/SurfaceForegroundColorEventHandler.cs`
      - [ ] `src/Greenshot.Base/Interfaces/SurfaceLineThicknessEventArgs.cs`
      - [ ] `src/Greenshot.Base/Interfaces/SurfaceLineThicknessEventHandler.cs`
      - [ ] `src/Greenshot.Base/Interfaces/SurfaceMessageEventArgs.cs`
      - [ ] `src/Greenshot.Base/Interfaces/SurfaceMessageEventHandler.cs`
      - [ ] `src/Greenshot.Base/Interfaces/SurfaceMessageTyp.cs`
      - [ ] `src/Greenshot.Base/Interfaces/SurfaceShadowEventArgs.cs`
      - [ ] `src/Greenshot.Base/Interfaces/SurfaceShadowEventHandler.cs`
      - [ ] `src/Greenshot.Base/Interfaces/SurfaceSizeChangeEventHandler.cs`
      - [ ] `src/Greenshot.Base/Interfaces/TrayBalloonLevel.cs`
      - 📁 `src/Greenshot.Base/Interfaces/Video/`
        - [ ] `src/Greenshot.Base/Interfaces/Video/AudioCaptureSource.cs`
        - [ ] `src/Greenshot.Base/Interfaces/Video/AudioSampleEventArgs.cs`
        - [ ] `src/Greenshot.Base/Interfaces/Video/IAudioCaptureProvider.cs`
        - [ ] `src/Greenshot.Base/Interfaces/Video/IVideoCaptureService.cs`
        - [ ] `src/Greenshot.Base/Interfaces/Video/IVideoRecordingSession.cs`
        - [ ] `src/Greenshot.Base/Interfaces/Video/RecordingEventArgs.cs`
        - [ ] `src/Greenshot.Base/Interfaces/Video/RecordingState.cs`
        - [ ] `src/Greenshot.Base/Interfaces/Video/VideoCaptureOptions.cs`
        - [ ] `src/Greenshot.Base/Interfaces/Video/VideoCaptureTarget.cs`
        - [ ] `src/Greenshot.Base/Interfaces/Video/VideoColorMode.cs`
        - [ ] `src/Greenshot.Base/Interfaces/Video/VideoEncodingPreset.cs`
        - [ ] `src/Greenshot.Base/Interfaces/Video/VideoFormat.cs`
        - [ ] `src/Greenshot.Base/Interfaces/Video/VideoRecordingResult.cs`
        - [ ] `src/Greenshot.Base/Interfaces/Video/WindowResizeBehavior.cs`
    - 📁 `src/Greenshot.Base/Languages/`
      - [ ] `src/Greenshot.Base/Languages/ICoreLanguage.cs`
      - [ ] `src/Greenshot.Base/Languages/IEditorLanguage.cs`
      - [ ] `src/Greenshot.Base/Languages/IRecipeLanguage.cs`
      - [ ] `src/Greenshot.Base/Languages/ISelfServiceLanguage.cs`
      - [ ] `src/Greenshot.Base/Languages/ISettingsLanguage.cs`
      - [ ] `src/Greenshot.Base/Languages/IWelcomeLanguage.cs`
      - [ ] `src/Greenshot.Base/Languages/LanguageLogListener.cs`
      - [ ] `src/Greenshot.Base/Languages/Texts.cs`
    - [ ] `src/Greenshot.Base/log4net-embedded.xml`
    - 📁 `src/Greenshot.Base/Native/`
      - [ ] `src/Greenshot.Base/Native/AppUserModelId.cs`
      - 📁 `src/Greenshot.Base/Native/Audio/`
        - [ ] `src/Greenshot.Base/Native/Audio/NativeAudioInterop.cs`
        - [ ] `src/Greenshot.Base/Native/Audio/WasapiAudioCaptureProvider.cs`
      - 📁 `src/Greenshot.Base/Native/DirectX/`
        - [ ] `src/Greenshot.Base/Native/DirectX/D3D11_BOX.cs`
        - [ ] `src/Greenshot.Base/Native/DirectX/D3D11_CPU_ACCESS_FLAG.cs`
        - [ ] `src/Greenshot.Base/Native/DirectX/D3D11_MAP.cs`
        - [ ] `src/Greenshot.Base/Native/DirectX/D3D11_MAPPED_SUBRESOURCE.cs`
        - [ ] `src/Greenshot.Base/Native/DirectX/D3D11_SUBRESOURCE_DATA.cs`
        - [ ] `src/Greenshot.Base/Native/DirectX/D3D11_TEXTURE2D_DESC.cs`
        - [ ] `src/Greenshot.Base/Native/DirectX/D3D11_USAGE.cs`
        - [ ] `src/Greenshot.Base/Native/DirectX/DXGI_SAMPLE_DESC.cs`
        - [ ] `src/Greenshot.Base/Native/DirectX/ID3D11Device.cs`
        - [ ] `src/Greenshot.Base/Native/DirectX/ID3D11DeviceContext.cs`
        - [ ] `src/Greenshot.Base/Native/DirectX/ID3D11Resource.cs`
        - [ ] `src/Greenshot.Base/Native/DirectX/ID3D11Texture2D.cs`
        - [ ] `src/Greenshot.Base/Native/DirectX/IDirect3DDxgiInterfaceAccess.cs`
        - [ ] `src/Greenshot.Base/Native/DirectX/IDXGIDevice.cs`
        - [ ] `src/Greenshot.Base/Native/DirectX/IDXGISurface.cs`
        - [ ] `src/Greenshot.Base/Native/DirectX/IGraphicsCaptureItemInterop.cs`
        - [ ] `src/Greenshot.Base/Native/DirectX/IGraphicsCaptureSession3.cs`
        - [ ] `src/Greenshot.Base/Native/DirectX/SharedFrameInterop.cs`
      - [ ] `src/Greenshot.Base/Native/HalfHelper.cs`
      - [ ] `src/Greenshot.Base/Native/HdrDisplayInfo.cs`
      - [ ] `src/Greenshot.Base/Native/HdrImageToneMapping.cs`
      - [ ] `src/Greenshot.Base/Native/HdrToneMapper.cs`
      - [ ] `src/Greenshot.Base/Native/PowerHelper.cs`
      - [ ] `src/Greenshot.Base/Native/ProcessHelper.cs`
      - 📁 `src/Greenshot.Base/Native/Toasts/`
        - [ ] `src/Greenshot.Base/Native/Toasts/DesktopToasts.cs`
        - [ ] `src/Greenshot.Base/Native/Toasts/ToastActivator.cs`
        - [ ] `src/Greenshot.Base/Native/Toasts/ToastContent.cs`
      - [ ] `src/Greenshot.Base/Native/WindowsGraphicsCaptureInterop.cs`
    - 📁 `src/Greenshot.Base/Recipes/`
      - [ ] `src/Greenshot.Base/Recipes/AnnotationProperties.cs`
      - [ ] `src/Greenshot.Base/Recipes/CaptureRecipe.cs`
      - [ ] `src/Greenshot.Base/Recipes/CaptureSourceType.cs`
      - [ ] `src/Greenshot.Base/Recipes/ConditionalBranch.cs`
      - 📁 `src/Greenshot.Base/Recipes/Contracts/`
        - [ ] `src/Greenshot.Base/Recipes/Contracts/ContractDataType.cs`
        - [ ] `src/Greenshot.Base/Recipes/Contracts/Contracts.cs`
        - [ ] `src/Greenshot.Base/Recipes/Contracts/PayloadEnums.cs`
        - [ ] `src/Greenshot.Base/Recipes/Contracts/RecipeContract.cs`
        - [ ] `src/Greenshot.Base/Recipes/Contracts/StepContract.cs`
        - [ ] `src/Greenshot.Base/Recipes/Contracts/StepContractAttributes.cs`
      - 📁 `src/Greenshot.Base/Recipes/Expressions/`
        - [ ] `src/Greenshot.Base/Recipes/Expressions/RecipeExpressionHelp.cs`
        - [ ] `src/Greenshot.Base/Recipes/Expressions/RecipeExpressions.cs`
      - [ ] `src/Greenshot.Base/Recipes/FlowDefinition.cs`
      - [ ] `src/Greenshot.Base/Recipes/HdrOutput.cs`
      - [ ] `src/Greenshot.Base/Recipes/IBuiltInRecipeProvider.cs`
      - [ ] `src/Greenshot.Base/Recipes/IRecipeCatalog.cs`
      - [ ] `src/Greenshot.Base/Recipes/IRecipeConfiguration.cs`
      - [ ] `src/Greenshot.Base/Recipes/IRecipeDrawableRegistry.cs`
      - [ ] `src/Greenshot.Base/Recipes/IRecipeEditorService.cs`
      - [ ] `src/Greenshot.Base/Recipes/IRecipeManager.cs`
      - [ ] `src/Greenshot.Base/Recipes/IRecipeOptionsConfiguration.cs`
      - 📁 `src/Greenshot.Base/Recipes/Pipeline/`
        - [ ] `src/Greenshot.Base/Recipes/Pipeline/CaptureFlowContext.cs`
        - [ ] `src/Greenshot.Base/Recipes/Pipeline/CaptureFlowHandle.cs`
        - [ ] `src/Greenshot.Base/Recipes/Pipeline/CaptureFlowImages.cs`
        - [ ] `src/Greenshot.Base/Recipes/Pipeline/CaptureFlowResult.cs`
        - [ ] `src/Greenshot.Base/Recipes/Pipeline/CaptureFlowState.cs`
        - [ ] `src/Greenshot.Base/Recipes/Pipeline/CapturePayload.cs`
        - [ ] `src/Greenshot.Base/Recipes/Pipeline/ConditionalCaptureStep.cs`
        - [ ] `src/Greenshot.Base/Recipes/Pipeline/ExportOutcome.cs`
        - [ ] `src/Greenshot.Base/Recipes/Pipeline/FlowConcurrency.cs`
        - [ ] `src/Greenshot.Base/Recipes/Pipeline/FlowTriggerContext.cs`
        - [ ] `src/Greenshot.Base/Recipes/Pipeline/ICaptureFlowRunner.cs`
        - [ ] `src/Greenshot.Base/Recipes/Pipeline/ICapturePayload.cs`
        - [ ] `src/Greenshot.Base/Recipes/Pipeline/ICapturePipeline.cs`
        - [ ] `src/Greenshot.Base/Recipes/Pipeline/ICaptureSource.cs`
        - [ ] `src/Greenshot.Base/Recipes/Pipeline/ICaptureStep.cs`
        - [ ] `src/Greenshot.Base/Recipes/Pipeline/IEvaluatesOwnParameters.cs`
        - [ ] `src/Greenshot.Base/Recipes/Pipeline/IInteractiveCaptureSelector.cs`
        - [ ] `src/Greenshot.Base/Recipes/Pipeline/IRecipeStepProvider.cs`
        - [x] `src/Greenshot.Base/Recipes/Pipeline/IRequiresExternalCommandAuthorization.cs`
        - [ ] `src/Greenshot.Base/Recipes/Pipeline/IStepCondition.cs`
        - [ ] `src/Greenshot.Base/Recipes/Pipeline/IStepRegistry.cs`
        - [ ] `src/Greenshot.Base/Recipes/Pipeline/IUsesDestinations.cs`
        - [ ] `src/Greenshot.Base/Recipes/Pipeline/SelectionResult.cs`
        - [ ] `src/Greenshot.Base/Recipes/Pipeline/StepRegistry.cs`
      - [ ] `src/Greenshot.Base/Recipes/PromptChoice.cs`
      - [ ] `src/Greenshot.Base/Recipes/RecipeAuthor.cs`
      - [ ] `src/Greenshot.Base/Recipes/RecipeComposer.cs`
      - [ ] `src/Greenshot.Base/Recipes/RecipeConfigHelper.cs`
      - [ ] `src/Greenshot.Base/Recipes/RecipeDetails.cs`
      - [ ] `src/Greenshot.Base/Recipes/RecipeDrawableRegistry.cs`
      - [ ] `src/Greenshot.Base/Recipes/RecipeExtension.cs`
      - [ ] `src/Greenshot.Base/Recipes/RecipeFlowConfig.cs`
      - [ ] `src/Greenshot.Base/Recipes/RecipeNodeConfig.cs`
      - [ ] `src/Greenshot.Base/Recipes/RecipeOption.cs`
      - [ ] `src/Greenshot.Base/Recipes/RecipeOptionsConfigurationImpl.cs`
      - [ ] `src/Greenshot.Base/Recipes/RecipeOptionStore.cs`
      - [ ] `src/Greenshot.Base/Recipes/RecipeParameterJsonContext.cs`
      - [ ] `src/Greenshot.Base/Recipes/RecipeParameterTypes.cs`
      - [ ] `src/Greenshot.Base/Recipes/RecipeRequirement.cs`
      - [ ] `src/Greenshot.Base/Recipes/RecipeSerializer.cs`
      - [ ] `src/Greenshot.Base/Recipes/RecipeSlots.cs`
      - [ ] `src/Greenshot.Base/Recipes/RecipeStepConfig.cs`
      - [ ] `src/Greenshot.Base/Recipes/RecipeText.cs`
      - [ ] `src/Greenshot.Base/Recipes/RecipeTextDiff.cs`
      - [x] `src/Greenshot.Base/Recipes/RecipeValidator.cs`
      - 📁 `src/Greenshot.Base/Recipes/Sources/`
        - [ ] `src/Greenshot.Base/Recipes/Sources/ActiveWindowCaptureSource.cs`
        - [x] `src/Greenshot.Base/Recipes/Sources/ClipboardCaptureSource.cs`
        - [ ] `src/Greenshot.Base/Recipes/Sources/CompositeCaptureSource.cs`
        - [x] `src/Greenshot.Base/Recipes/Sources/CurrentEditorCaptureSource.cs`
        - [ ] `src/Greenshot.Base/Recipes/Sources/CursorCaptureSource.cs`
        - [x] `src/Greenshot.Base/Recipes/Sources/FileCaptureSource.cs`
        - [ ] `src/Greenshot.Base/Recipes/Sources/LastRegionCaptureSource.cs`
        - [ ] `src/Greenshot.Base/Recipes/Sources/LiveScreenCaptureSource.cs`
        - [ ] `src/Greenshot.Base/Recipes/Sources/ScreenCaptureSource.cs`
      - 📁 `src/Greenshot.Base/Recipes/Triggers/`
        - [ ] `src/Greenshot.Base/Recipes/Triggers/AiToolTrigger.cs`
        - [ ] `src/Greenshot.Base/Recipes/Triggers/CommandlineArgument.cs`
        - [ ] `src/Greenshot.Base/Recipes/Triggers/CommandlineTrigger.cs`
        - [ ] `src/Greenshot.Base/Recipes/Triggers/ExtensionTrigger.cs`
        - [ ] `src/Greenshot.Base/Recipes/Triggers/IEditorTrigger.cs`
        - [ ] `src/Greenshot.Base/Recipes/Triggers/ITrigger.cs`
        - [ ] `src/Greenshot.Base/Recipes/Triggers/ITriggerManager.cs`
        - [ ] `src/Greenshot.Base/Recipes/Triggers/OpenFileTrigger.cs`
        - [ ] `src/Greenshot.Base/Recipes/Triggers/TriggerBase.cs`
        - [ ] `src/Greenshot.Base/Recipes/Triggers/TriggerConfig.cs`
        - [ ] `src/Greenshot.Base/Recipes/Triggers/TriggerEventArgs.cs`
        - [ ] `src/Greenshot.Base/Recipes/Triggers/TriggerRecipePreparer.cs`
      - [ ] `src/Greenshot.Base/Recipes/WellKnownStepTypes.cs`
    - 📁 `src/Greenshot.Base/Resources/`
      - 📁 `src/Greenshot.Base/Resources/GreenshotResources/`
        - [ ] `src/Greenshot.Base/Resources/GreenshotResources/Checkerboard.Image.png`
        - [ ] `src/Greenshot.Base/Resources/GreenshotResources/Clipboard.Image.png`
        - [ ] `src/Greenshot.Base/Resources/GreenshotResources/Close.Image.png`
        - [ ] `src/Greenshot.Base/Resources/GreenshotResources/Email.Image.png`
        - [ ] `src/Greenshot.Base/Resources/GreenshotResources/Greenshot.Icon.ico`
        - [ ] `src/Greenshot.Base/Resources/GreenshotResources/Printer.Image.png`
        - [ ] `src/Greenshot.Base/Resources/GreenshotResources/Save.Image.png`
    - 📁 `src/Greenshot.Base/Serialization/`
      - [ ] `src/Greenshot.Base/Serialization/GreenshotJson.cs`
      - [ ] `src/Greenshot.Base/Serialization/LenientConverters.cs`
      - [ ] `src/Greenshot.Base/Serialization/ObjectValueConverter.cs`
    - 📁 `src/Greenshot.Base/Threading/`
      - [ ] `src/Greenshot.Base/Threading/AsyncCommand.cs`
      - [ ] `src/Greenshot.Base/Threading/AsyncExtensions.cs`
      - [ ] `src/Greenshot.Base/Threading/FlowDiagnostics.cs`
      - [ ] `src/Greenshot.Base/Threading/HousekeepingService.cs`
      - [ ] `src/Greenshot.Base/Threading/IHousekeeping.cs`
      - [ ] `src/Greenshot.Base/Threading/InlineUiDispatcher.cs`
      - [ ] `src/Greenshot.Base/Threading/IStaWorker.cs`
      - [ ] `src/Greenshot.Base/Threading/IUiDispatcher.cs`
      - [ ] `src/Greenshot.Base/Threading/OleMessageFilter.cs`
      - [ ] `src/Greenshot.Base/Threading/ProcessExtensions.cs`
      - [ ] `src/Greenshot.Base/Threading/StaWorker.cs`
      - [ ] `src/Greenshot.Base/Threading/StaWorkerFactory.cs`
      - [ ] `src/Greenshot.Base/Threading/SynchronizationContextUiDispatcher.cs`
      - [ ] `src/Greenshot.Base/Threading/Tcs.cs`
      - [ ] `src/Greenshot.Base/Threading/ThreadAssert.cs`
      - [ ] `src/Greenshot.Base/Threading/ThreadPoolSwitch.cs`
      - [ ] `src/Greenshot.Base/Threading/UiDispatcher.cs`
      - [ ] `src/Greenshot.Base/Threading/UiDispatcherExtensions.cs`
      - [ ] `src/Greenshot.Base/Threading/UiStallWatchdog.cs`
      - [ ] `src/Greenshot.Base/Threading/UserQuestions.cs`
      - [ ] `src/Greenshot.Base/Threading/WinFormsContextGuard.cs`
      - [ ] `src/Greenshot.Base/Threading/WpfUiDispatcher.cs`
    - 📁 `src/Greenshot.Base/Trust/`
      - [ ] `src/Greenshot.Base/Trust/ContentHash.cs`
      - [x] `src/Greenshot.Base/Trust/FileApprovals.cs`
      - [x] `src/Greenshot.Base/Trust/ProtectedRecordFile.cs`
    - 📁 `src/Greenshot.Base/Video/`
      - [ ] `src/Greenshot.Base/Video/CaptureDeviceRecordingSession.cs`
      - [ ] `src/Greenshot.Base/Video/WindowsGraphicsCaptureVideoService.cs`
      - [ ] `src/Greenshot.Base/Video/WindowsGraphicsCaptureVideoSession.cs`
    - [ ] `src/Greenshot.Base/WellKnownDestinations.cs`
    - 📁 `src/Greenshot.Base/Wpf/`
      - [ ] `src/Greenshot.Base/Wpf/ComboBoxHelper.cs`
      - [ ] `src/Greenshot.Base/Wpf/DestinationPicker.cs`
      - [ ] `src/Greenshot.Base/Wpf/EnumDisplayer.cs`
      - [ ] `src/Greenshot.Base/Wpf/FontSizeExtension.cs`
      - [ ] `src/Greenshot.Base/Wpf/HardwareRendering.cs`
      - [ ] `src/Greenshot.Base/Wpf/IniValueConverter.cs`
      - [ ] `src/Greenshot.Base/Wpf/KeyHelpView.cs`
      - [ ] `src/Greenshot.Base/Wpf/KeyMapEditor.cs`
      - [ ] `src/Greenshot.Base/Wpf/LiveCaptureImage.cs`
      - [ ] `src/Greenshot.Base/Wpf/LiveRegion.cs`
      - [ ] `src/Greenshot.Base/Wpf/NotifyingWindowAutomationPeer.cs`
      - [ ] `src/Greenshot.Base/Wpf/RelayCommand.cs`
      - [ ] `src/Greenshot.Base/Wpf/SeeThroughWindow.cs`
      - [ ] `src/Greenshot.Base/Wpf/SliderValueBox.cs`
      - 📁 `src/Greenshot.Base/Wpf/Styles/`
        - [ ] `src/Greenshot.Base/Wpf/Styles/ButtonStyles.xaml`
        - [ ] `src/Greenshot.Base/Wpf/Styles/CardStyles.xaml`
        - [ ] `src/Greenshot.Base/Wpf/Styles/CheckBoxStyles.xaml`
        - [ ] `src/Greenshot.Base/Wpf/Styles/ComboBoxStyles.xaml`
        - [ ] `src/Greenshot.Base/Wpf/Styles/ExpanderStyles.xaml`
        - [ ] `src/Greenshot.Base/Wpf/Styles/FocusStyles.xaml`
        - [ ] `src/Greenshot.Base/Wpf/Styles/GreenshotStyles.xaml`
        - [ ] `src/Greenshot.Base/Wpf/Styles/GroupBoxStyles.xaml`
        - [ ] `src/Greenshot.Base/Wpf/Styles/ListViewStyles.xaml`
        - [ ] `src/Greenshot.Base/Wpf/Styles/MenuStyles.xaml`
        - [ ] `src/Greenshot.Base/Wpf/Styles/PillStyles.xaml`
        - [ ] `src/Greenshot.Base/Wpf/Styles/ScrollBarStyles.xaml`
        - [ ] `src/Greenshot.Base/Wpf/Styles/SliderStyles.xaml`
        - [ ] `src/Greenshot.Base/Wpf/Styles/TabStyles.xaml`
        - [ ] `src/Greenshot.Base/Wpf/Styles/TextStyles.xaml`
      - [ ] `src/Greenshot.Base/Wpf/TemplatePreview.cs`
      - [ ] `src/Greenshot.Base/Wpf/TextExtension.cs`
      - [ ] `src/Greenshot.Base/Wpf/ThemedControls.cs`
      - [ ] `src/Greenshot.Base/Wpf/ThemedMenu.cs`
      - [ ] `src/Greenshot.Base/Wpf/ThemedMessageBox.cs`
      - [ ] `src/Greenshot.Base/Wpf/ThemedTitleBar.cs`
      - [ ] `src/Greenshot.Base/Wpf/ThemeManager.cs`
      - [ ] `src/Greenshot.Base/Wpf/ThemePalette.cs`
      - [ ] `src/Greenshot.Base/Wpf/ThemeScope.cs`
      - [ ] `src/Greenshot.Base/Wpf/ThumbnailWindow.cs`
      - [ ] `src/Greenshot.Base/Wpf/ValueSlider.cs`
      - 📁 `src/Greenshot.Base/Wpf/ViewModels/`
        - [ ] `src/Greenshot.Base/Wpf/ViewModels/ChordStepViewModel.cs`
        - [ ] `src/Greenshot.Base/Wpf/ViewModels/HotkeyEditorViewModel.cs`
        - [ ] `src/Greenshot.Base/Wpf/ViewModels/ServerAccountViewModel.cs`
        - [x] `src/Greenshot.Base/Wpf/ViewModels/ServerSignInViewModel.cs`
      - 📁 `src/Greenshot.Base/Wpf/Views/`
        - [ ] `src/Greenshot.Base/Wpf/Views/DefinitionApprovalWindow.xaml`
        - [ ] `src/Greenshot.Base/Wpf/Views/DefinitionApprovalWindow.xaml.cs`
        - [ ] `src/Greenshot.Base/Wpf/Views/DefinitionListView.xaml`
        - [ ] `src/Greenshot.Base/Wpf/Views/DefinitionListView.xaml.cs`
        - [ ] `src/Greenshot.Base/Wpf/Views/ExpressionHelpWindow.xaml`
        - [ ] `src/Greenshot.Base/Wpf/Views/ExpressionHelpWindow.xaml.cs`
        - [ ] `src/Greenshot.Base/Wpf/Views/HotkeyDisplayView.xaml`
        - [ ] `src/Greenshot.Base/Wpf/Views/HotkeyDisplayView.xaml.cs`
        - [ ] `src/Greenshot.Base/Wpf/Views/HotkeyEditorView.CaptureBox.cs`
        - [ ] `src/Greenshot.Base/Wpf/Views/HotkeyEditorView.xaml`
        - [ ] `src/Greenshot.Base/Wpf/Views/HotkeyEditorView.xaml.cs`
        - [ ] `src/Greenshot.Base/Wpf/Views/KeyCapBadgeView.xaml`
        - [ ] `src/Greenshot.Base/Wpf/Views/KeyCapBadgeView.xaml.cs`
        - [ ] `src/Greenshot.Base/Wpf/Views/ProgressWindow.cs`
        - [ ] `src/Greenshot.Base/Wpf/Views/QualityWindow.cs`
        - [ ] `src/Greenshot.Base/Wpf/Views/ServerAccountView.xaml`
        - [ ] `src/Greenshot.Base/Wpf/Views/ServerAccountView.xaml.cs`
        - [ ] `src/Greenshot.Base/Wpf/Views/ServerSignInWindow.xaml`
        - [ ] `src/Greenshot.Base/Wpf/Views/ServerSignInWindow.xaml.cs`
      - [ ] `src/Greenshot.Base/Wpf/WindowFrameTheme.cs`
      - [ ] `src/Greenshot.Base/Wpf/WindowsAccent.cs`
      - [ ] `src/Greenshot.Base/Wpf/WindowsTextScale.cs`
  - 📁 `src/Greenshot.BrowserExtension/`
    - [x] `src/Greenshot.BrowserExtension/background.js`
    - 📁 `src/Greenshot.BrowserExtension/icons/`
      - [ ] `src/Greenshot.BrowserExtension/icons/g.svg`
      - [ ] `src/Greenshot.BrowserExtension/icons/icon-128.png`
      - [ ] `src/Greenshot.BrowserExtension/icons/icon-16.png`
      - [ ] `src/Greenshot.BrowserExtension/icons/icon-32.png`
      - [ ] `src/Greenshot.BrowserExtension/icons/icon-48.png`
    - [x] `src/Greenshot.BrowserExtension/manifest.json`
    - 📁 `src/Greenshot.BrowserExtension/options/`
      - [x] `src/Greenshot.BrowserExtension/options/options.html`
      - [x] `src/Greenshot.BrowserExtension/options/options.js`
    - 📁 `src/Greenshot.BrowserExtension/popup/`
      - [x] `src/Greenshot.BrowserExtension/popup/popup.css`
      - [x] `src/Greenshot.BrowserExtension/popup/popup.html`
      - [x] `src/Greenshot.BrowserExtension/popup/popup.js`
  - 📁 `src/Greenshot.BuildTasks/`
    - [ ] `src/Greenshot.BuildTasks/EmojiDataTask.cs`
    - [ ] `src/Greenshot.BuildTasks/Greenshot.BuildTasks.csproj`
  - 📁 `src/Greenshot.Editor/`
    - 📁 `src/Greenshot.Editor/Configuration/`
      - [ ] `src/Greenshot.Editor/Configuration/EditorConfigurationHelper.cs`
      - [ ] `src/Greenshot.Editor/Configuration/EditorConfigurationImpl.cs`
      - [ ] `src/Greenshot.Editor/Configuration/GreenshotEditorObjectValueConverter.cs`
      - [ ] `src/Greenshot.Editor/Configuration/IEditorConfiguration.cs`
    - 📁 `src/Greenshot.Editor/Controls/`
      - [ ] `src/Greenshot.Editor/Controls/BindableToolStripButton.cs`
      - [ ] `src/Greenshot.Editor/Controls/BindableToolStripComboBox.cs`
      - [ ] `src/Greenshot.Editor/Controls/BindableToolStripDropDownButton.cs`
      - [ ] `src/Greenshot.Editor/Controls/CaptureWindowMenuBuilder.cs`
      - [ ] `src/Greenshot.Editor/Controls/ColorDescription.cs`
      - [ ] `src/Greenshot.Editor/Controls/CustomToolStripProfessionalRenderer.cs`
      - [ ] `src/Greenshot.Editor/Controls/DestinationMenuBuilder.cs`
      - [ ] `src/Greenshot.Editor/Controls/EditorTheme.cs`
      - 📁 `src/Greenshot.Editor/Controls/Emoji/`
        - [ ] `src/Greenshot.Editor/Controls/Emoji/ChunkHelper.cs`
        - [ ] `src/Greenshot.Editor/Controls/Emoji/emoji-test.txt`
        - [ ] `src/Greenshot.Editor/Controls/Emoji/EmojiControl.cs`
        - [ ] `src/Greenshot.Editor/Controls/Emoji/EmojiData.cs`
        - [ ] `src/Greenshot.Editor/Controls/Emoji/EmojiPicker.xaml`
        - [ ] `src/Greenshot.Editor/Controls/Emoji/EmojiPicker.xaml.cs`
        - [ ] `src/Greenshot.Editor/Controls/Emoji/EmojiPickerButton.xaml`
        - [ ] `src/Greenshot.Editor/Controls/Emoji/EmojiPickerButton.xaml.cs`
        - [ ] `src/Greenshot.Editor/Controls/Emoji/EmojiPickerViewModel.cs`
        - [ ] `src/Greenshot.Editor/Controls/Emoji/Emojis.cs`
      - [ ] `src/Greenshot.Editor/Controls/FontFamilyComboBox.cs`
      - [ ] `src/Greenshot.Editor/Controls/MenuStripEx.cs`
      - [ ] `src/Greenshot.Editor/Controls/NonJumpingPanel.cs`
      - [ ] `src/Greenshot.Editor/Controls/Pipette.cs`
      - [ ] `src/Greenshot.Editor/Controls/ToolStripColorButton.cs`
      - [ ] `src/Greenshot.Editor/Controls/ToolStripEx.cs`
      - [ ] `src/Greenshot.Editor/Controls/ToolStripNumericUpDown.cs`
    - 📁 `src/Greenshot.Editor/Destinations/`
      - [ ] `src/Greenshot.Editor/Destinations/EditorDestination.cs`
    - 📁 `src/Greenshot.Editor/Drawing/`
      - 📁 `src/Greenshot.Editor/Drawing/Adorners/`
        - [ ] `src/Greenshot.Editor/Drawing/Adorners/AbstractAdorner.cs`
        - [ ] `src/Greenshot.Editor/Drawing/Adorners/MoveAdorner.cs`
        - [ ] `src/Greenshot.Editor/Drawing/Adorners/ResizeAdorner.cs`
        - [ ] `src/Greenshot.Editor/Drawing/Adorners/TargetAdorner.cs`
      - [ ] `src/Greenshot.Editor/Drawing/ArrowContainer.cs`
      - [ ] `src/Greenshot.Editor/Drawing/CropContainer.cs`
      - [ ] `src/Greenshot.Editor/Drawing/CursorContainer.cs`
      - [ ] `src/Greenshot.Editor/Drawing/CutMarkContainer.cs`
      - [ ] `src/Greenshot.Editor/Drawing/CutMarkStyle.cs`
      - [ ] `src/Greenshot.Editor/Drawing/CutShadow.cs`
      - [ ] `src/Greenshot.Editor/Drawing/DrawableContainer.cs`
      - [ ] `src/Greenshot.Editor/Drawing/DrawableContainerClipboard.cs`
      - [ ] `src/Greenshot.Editor/Drawing/DrawableContainerList.cs`
      - [ ] `src/Greenshot.Editor/Drawing/ElementDrawing.cs`
      - [ ] `src/Greenshot.Editor/Drawing/ElementStyleClipboard.cs`
      - [ ] `src/Greenshot.Editor/Drawing/EllipseContainer.cs`
      - 📁 `src/Greenshot.Editor/Drawing/Emoji/`
        - [ ] `src/Greenshot.Editor/Drawing/Emoji/EmojiContainer.cs`
        - [ ] `src/Greenshot.Editor/Drawing/Emoji/EmojiRenderer.cs`
        - [ ] `src/Greenshot.Editor/Drawing/Emoji/Twemoji.Mozilla.woff`
      - 📁 `src/Greenshot.Editor/Drawing/Fields/`
        - [ ] `src/Greenshot.Editor/Drawing/Fields/AbstractFieldHolder.cs`
        - [ ] `src/Greenshot.Editor/Drawing/Fields/AbstractFieldHolderWithChildren.cs`
        - 📁 `src/Greenshot.Editor/Drawing/Fields/Binding/`
          - [ ] `src/Greenshot.Editor/Drawing/Fields/Binding/AbstractBindingConverter.cs`
          - [ ] `src/Greenshot.Editor/Drawing/Fields/Binding/BidirectionalBinding.cs`
          - [ ] `src/Greenshot.Editor/Drawing/Fields/Binding/DecimalDoublePercentageConverter.cs`
          - [ ] `src/Greenshot.Editor/Drawing/Fields/Binding/DecimalFloatConverter.cs`
          - [ ] `src/Greenshot.Editor/Drawing/Fields/Binding/DecimalIntConverter.cs`
          - [ ] `src/Greenshot.Editor/Drawing/Fields/Binding/IBindingConverter.cs`
          - [ ] `src/Greenshot.Editor/Drawing/Fields/Binding/IBindingValidator.cs`
          - [ ] `src/Greenshot.Editor/Drawing/Fields/Binding/NotNullValidator.cs`
        - [ ] `src/Greenshot.Editor/Drawing/Fields/Field.cs`
        - [ ] `src/Greenshot.Editor/Drawing/Fields/FieldAggregator.cs`
        - [ ] `src/Greenshot.Editor/Drawing/Fields/FieldType.cs`
      - [ ] `src/Greenshot.Editor/Drawing/FilterContainer.cs`
      - 📁 `src/Greenshot.Editor/Drawing/Filters/`
        - [ ] `src/Greenshot.Editor/Drawing/Filters/AbstractFilter.cs`
        - [ ] `src/Greenshot.Editor/Drawing/Filters/BlurFilter.cs`
        - [ ] `src/Greenshot.Editor/Drawing/Filters/BrightnessFilter.cs`
        - [ ] `src/Greenshot.Editor/Drawing/Filters/ElementImageFilters.cs`
        - [ ] `src/Greenshot.Editor/Drawing/Filters/GrayscaleFilter.cs`
        - [ ] `src/Greenshot.Editor/Drawing/Filters/HighlightFilter.cs`
        - [ ] `src/Greenshot.Editor/Drawing/Filters/IFilter.cs`
        - [ ] `src/Greenshot.Editor/Drawing/Filters/MagnifierFilter.cs`
        - [ ] `src/Greenshot.Editor/Drawing/Filters/PixelizationFilter.cs`
      - [ ] `src/Greenshot.Editor/Drawing/FreehandContainer.cs`
      - [ ] `src/Greenshot.Editor/Drawing/HighlightContainer.cs`
      - [ ] `src/Greenshot.Editor/Drawing/IconContainer.cs`
      - [ ] `src/Greenshot.Editor/Drawing/ImageContainer.cs`
      - [ ] `src/Greenshot.Editor/Drawing/ImageContainerPlacement.cs`
      - [ ] `src/Greenshot.Editor/Drawing/LineContainer.cs`
      - [ ] `src/Greenshot.Editor/Drawing/MetafileContainer.cs`
      - [ ] `src/Greenshot.Editor/Drawing/ObfuscateContainer.cs`
      - [ ] `src/Greenshot.Editor/Drawing/ObfuscationStrength.cs`
      - [ ] `src/Greenshot.Editor/Drawing/Positions.cs`
      - [ ] `src/Greenshot.Editor/Drawing/RectangleContainer.cs`
      - [ ] `src/Greenshot.Editor/Drawing/SpeechbubbleContainer.cs`
      - [ ] `src/Greenshot.Editor/Drawing/StepLabelContainer.cs`
      - [ ] `src/Greenshot.Editor/Drawing/Surface.cs`
      - [ ] `src/Greenshot.Editor/Drawing/Surface.SelectionBox.cs`
      - [ ] `src/Greenshot.Editor/Drawing/SurfaceAccessibleObject.cs`
      - [ ] `src/Greenshot.Editor/Drawing/SvgContainer.cs`
      - [ ] `src/Greenshot.Editor/Drawing/TextContainer.cs`
      - [ ] `src/Greenshot.Editor/Drawing/TextRecognitionState.cs`
      - [ ] `src/Greenshot.Editor/Drawing/TornEdgeContainer.cs`
      - [ ] `src/Greenshot.Editor/Drawing/VectorGraphicsContainer.cs`
    - [ ] `src/Greenshot.Editor/EditorInitialize.cs`
    - [ ] `src/Greenshot.Editor/EditorPrewarm.cs`
    - 📁 `src/Greenshot.Editor/FileFormatHandlers/`
      - [ ] `src/Greenshot.Editor/FileFormatHandlers/AbstractFileFormatHandler.cs`
      - [ ] `src/Greenshot.Editor/FileFormatHandlers/DibFileFormatHandler.cs`
      - [ ] `src/Greenshot.Editor/FileFormatHandlers/GreenshotFileFormatHandler.cs`
      - [ ] `src/Greenshot.Editor/FileFormatHandlers/IconFileFormatHandler.cs`
      - [ ] `src/Greenshot.Editor/FileFormatHandlers/ImageSharpFileFormatHandler.cs`
      - [ ] `src/Greenshot.Editor/FileFormatHandlers/MetaFileFormatHandler.cs`
      - [ ] `src/Greenshot.Editor/FileFormatHandlers/SvgFileFormatHandler.cs`
      - [ ] `src/Greenshot.Editor/FileFormatHandlers/WicFileFormatHandler.cs`
      - [ ] `src/Greenshot.Editor/FileFormatHandlers/WicHdrImageDecoder.cs`
      - [ ] `src/Greenshot.Editor/FileFormatHandlers/WicHdrImageEncoder.cs`
    - 📁 `src/Greenshot.Editor/Forms/`
      - [ ] `src/Greenshot.Editor/Forms/EditorForm.cs`
      - [ ] `src/Greenshot.Editor/Forms/ImageEditorForm.cs`
      - [ ] `src/Greenshot.Editor/Forms/ImageEditorForm.Designer.cs`
      - [ ] `src/Greenshot.Editor/Forms/ImageEditorForm.Panels.cs`
      - [ ] `src/Greenshot.Editor/Forms/ImageEditorForm.resx`
    - [ ] `src/Greenshot.Editor/Greenshot.Editor.csproj`
    - 📁 `src/Greenshot.Editor/Helpers/`
      - [ ] `src/Greenshot.Editor/Helpers/BinaryFormatterHelper.cs`
      - [ ] `src/Greenshot.Editor/Helpers/Colors.cs`
      - [ ] `src/Greenshot.Editor/Helpers/CutOutHelper.cs`
      - [ ] `src/Greenshot.Editor/Helpers/GeometryHelper.cs`
      - [ ] `src/Greenshot.Editor/Helpers/IDoubleProcessor.cs`
      - [ ] `src/Greenshot.Editor/Helpers/LineAngleRoundBehavior.cs`
      - [ ] `src/Greenshot.Editor/Helpers/ScaleHelper.cs`
      - [ ] `src/Greenshot.Editor/Helpers/ShapeAngleRoundBehavior.cs`
      - [ ] `src/Greenshot.Editor/Helpers/ToolStripItemEndisabler.cs`
    - 📁 `src/Greenshot.Editor/icons/`
      - [ ] `src/Greenshot.Editor/icons/application-dock-090.png`
      - [ ] `src/Greenshot.Editor/icons/application-dock-180.png`
      - [ ] `src/Greenshot.Editor/icons/application-dock-270.png`
      - [ ] `src/Greenshot.Editor/icons/application-dock.png`
      - [ ] `src/Greenshot.Editor/icons/arrow-resize-090.png`
      - [ ] `src/Greenshot.Editor/icons/arrow-resize.png`
      - [ ] `src/Greenshot.Editor/icons/balloon.png`
      - [ ] `src/Greenshot.Editor/icons/fill-down.png`
      - [ ] `src/Greenshot.Editor/icons/fill-left.png`
      - [ ] `src/Greenshot.Editor/icons/fill-right.png`
      - [ ] `src/Greenshot.Editor/icons/fill-up.png`
      - [ ] `src/Greenshot.Editor/icons/notification-counter-01.png`
      - [ ] `src/Greenshot.Editor/icons/notification-counter-02.png`
      - [ ] `src/Greenshot.Editor/icons/notification-counter-03.png`
      - [ ] `src/Greenshot.Editor/icons/notification-counter-04.png`
      - [ ] `src/Greenshot.Editor/icons/notification-counter-05.png`
      - [ ] `src/Greenshot.Editor/icons/notification-counter-06.png`
      - [ ] `src/Greenshot.Editor/icons/notification-counter-07.png`
      - [ ] `src/Greenshot.Editor/icons/notification-counter-08.png`
      - [ ] `src/Greenshot.Editor/icons/notification-counter-09.png`
      - [ ] `src/Greenshot.Editor/icons/notification-counter-10.png`
      - [ ] `src/Greenshot.Editor/icons/notification-counter-11.png`
      - [ ] `src/Greenshot.Editor/icons/notification-counter-12.png`
      - [ ] `src/Greenshot.Editor/icons/notification-counter-13.png`
      - [ ] `src/Greenshot.Editor/icons/notification-counter-14.png`
      - [ ] `src/Greenshot.Editor/icons/notification-counter-15.png`
      - [ ] `src/Greenshot.Editor/icons/notification-counter-16.png`
      - [ ] `src/Greenshot.Editor/icons/notification-counter-17.png`
      - [ ] `src/Greenshot.Editor/icons/notification-counter-18.png`
      - [ ] `src/Greenshot.Editor/icons/notification-counter-19.png`
      - [ ] `src/Greenshot.Editor/icons/notification-counter-20-plus.png`
      - [ ] `src/Greenshot.Editor/icons/notification-counter-20.png`
      - [ ] `src/Greenshot.Editor/icons/resize.png`
    - 📁 `src/Greenshot.Editor/Memento/`
      - [ ] `src/Greenshot.Editor/Memento/AddElementMemento.cs`
      - [ ] `src/Greenshot.Editor/Memento/AddElementsMemento.cs`
      - [ ] `src/Greenshot.Editor/Memento/ChangeFieldHolderMemento.cs`
      - [ ] `src/Greenshot.Editor/Memento/ChangeFieldsMemento.cs`
      - [ ] `src/Greenshot.Editor/Memento/DeleteElementMemento.cs`
      - [ ] `src/Greenshot.Editor/Memento/DeleteElementsMemento.cs`
      - [ ] `src/Greenshot.Editor/Memento/DrawableContainerBoundsChangeMemento.cs`
      - [ ] `src/Greenshot.Editor/Memento/EmojiChangeMemento.cs`
      - [ ] `src/Greenshot.Editor/Memento/SurfaceBackgroundChangeMemento.cs`
      - [ ] `src/Greenshot.Editor/Memento/SurfaceCutOutMemento.cs`
      - [ ] `src/Greenshot.Editor/Memento/TextChangeMemento.cs`
      - [ ] `src/Greenshot.Editor/Memento/TornEdgeSettingsMemento.cs`
    - 📁 `src/Greenshot.Editor/Panels/`
      - [ ] `src/Greenshot.Editor/Panels/EditorPanelContext.cs`
      - [ ] `src/Greenshot.Editor/Panels/EditorPanelDock.cs`
      - [ ] `src/Greenshot.Editor/Panels/EditorPanelHost.cs`
      - 📁 `src/Greenshot.Editor/Panels/Effects/`
        - [ ] `src/Greenshot.Editor/Panels/Effects/EffectKind.cs`
        - [ ] `src/Greenshot.Editor/Panels/Effects/EffectPreset.cs`
        - [ ] `src/Greenshot.Editor/Panels/Effects/EffectsPanel.cs`
        - [ ] `src/Greenshot.Editor/Panels/Effects/EffectsPanelView.xaml`
        - [ ] `src/Greenshot.Editor/Panels/Effects/EffectsPanelView.xaml.cs`
        - [ ] `src/Greenshot.Editor/Panels/Effects/EffectsPanelViewModel.cs`
        - [ ] `src/Greenshot.Editor/Panels/Effects/ZoomPanImage.cs`
      - 📁 `src/Greenshot.Editor/Panels/Sections/`
        - [ ] `src/Greenshot.Editor/Panels/Sections/EmojiSection.cs`
        - [ ] `src/Greenshot.Editor/Panels/Sections/SizeAndPositionSection.cs`
        - [ ] `src/Greenshot.Editor/Panels/Sections/StyleAndSizeSection.cs`
        - [ ] `src/Greenshot.Editor/Panels/Sections/TornEdgesSection.cs`
      - [ ] `src/Greenshot.Editor/Panels/SelectionPanel.cs`
      - 📁 `src/Greenshot.Editor/Panels/ViewModels/`
        - [ ] `src/Greenshot.Editor/Panels/ViewModels/EmojiSectionViewModel.cs`
        - [ ] `src/Greenshot.Editor/Panels/ViewModels/SelectionPanelViewModel.cs`
        - [ ] `src/Greenshot.Editor/Panels/ViewModels/SizeAndPositionViewModel.cs`
        - [ ] `src/Greenshot.Editor/Panels/ViewModels/StyleAndSizeViewModel.cs`
        - [ ] `src/Greenshot.Editor/Panels/ViewModels/TornEdgesSectionViewModel.cs`
      - 📁 `src/Greenshot.Editor/Panels/Views/`
        - [ ] `src/Greenshot.Editor/Panels/Views/PanelDockView.xaml`
        - [ ] `src/Greenshot.Editor/Panels/Views/PanelDockView.xaml.cs`
        - [ ] `src/Greenshot.Editor/Panels/Views/SectionPresenter.cs`
        - [ ] `src/Greenshot.Editor/Panels/Views/SectionsPanel.cs`
        - [ ] `src/Greenshot.Editor/Panels/Views/SelectionPanelView.xaml`
        - [ ] `src/Greenshot.Editor/Panels/Views/SelectionPanelView.xaml.cs`
        - [ ] `src/Greenshot.Editor/Panels/Views/SizeAndPositionView.xaml`
        - [ ] `src/Greenshot.Editor/Panels/Views/SizeAndPositionView.xaml.cs`
        - [ ] `src/Greenshot.Editor/Panels/Views/StyleAndSizeView.xaml`
        - [ ] `src/Greenshot.Editor/Panels/Views/StyleAndSizeView.xaml.cs`
        - [ ] `src/Greenshot.Editor/Panels/Views/TornEdgesSectionView.xaml`
        - [ ] `src/Greenshot.Editor/Panels/Views/TornEdgesSectionView.xaml.cs`
    - 📁 `src/Greenshot.Editor/Resources/`
      - [ ] `src/Greenshot.Editor/Resources/addEllipseToolStripMenuItem.Image.png`
      - [ ] `src/Greenshot.Editor/Resources/addRectangleToolStripMenuItem.Image.png`
      - [ ] `src/Greenshot.Editor/Resources/addTextBoxToolStripMenuItem.Image.png`
      - [ ] `src/Greenshot.Editor/Resources/areaHighlightMenuItem.Image.png`
      - [ ] `src/Greenshot.Editor/Resources/arrowHeadBothMenuItem.Image.png`
      - [ ] `src/Greenshot.Editor/Resources/arrowHeadEndMenuItem.Image.png`
      - [ ] `src/Greenshot.Editor/Resources/arrowHeadNoneMenuItem.Image.png`
      - [ ] `src/Greenshot.Editor/Resources/arrowHeadsDropDownButton.Image.png`
      - [ ] `src/Greenshot.Editor/Resources/arrowHeadStartMenuItem.Image.png`
      - [ ] `src/Greenshot.Editor/Resources/AutoCrop.Image.png`
      - [ ] `src/Greenshot.Editor/Resources/blurToolStripMenuItem.Image.png`
      - [ ] `src/Greenshot.Editor/Resources/btnAlignBottom.Image.png`
      - [ ] `src/Greenshot.Editor/Resources/btnAlignCenter.Image.png`
      - [ ] `src/Greenshot.Editor/Resources/btnAlignLeft.Image.png`
      - [ ] `src/Greenshot.Editor/Resources/btnAlignMiddle.Image.png`
      - [ ] `src/Greenshot.Editor/Resources/btnAlignRight.Image.png`
      - [ ] `src/Greenshot.Editor/Resources/btnAlignTop.Image.png`
      - [ ] `src/Greenshot.Editor/Resources/btnArrow.Image.png`
      - [ ] `src/Greenshot.Editor/Resources/btnCancel.Image.png`
      - [ ] `src/Greenshot.Editor/Resources/btnClipboard.Image.png`
      - [ ] `src/Greenshot.Editor/Resources/btnConfirm.Image.png`
      - [ ] `src/Greenshot.Editor/Resources/btnCopy.Image.png`
      - [ ] `src/Greenshot.Editor/Resources/btnCrop.Image.png`
      - [ ] `src/Greenshot.Editor/Resources/btnCursor.Image.png`
      - [ ] `src/Greenshot.Editor/Resources/btnCut.Image.png`
      - [ ] `src/Greenshot.Editor/Resources/btnDelete.Image.png`
      - [ ] `src/Greenshot.Editor/Resources/btnEllipse.Image.png`
      - [ ] `src/Greenshot.Editor/Resources/btnFillColor.Image.png`
      - [ ] `src/Greenshot.Editor/Resources/btnFreehand.Image.png`
      - [ ] `src/Greenshot.Editor/Resources/btnHelp.Image.png`
      - [ ] `src/Greenshot.Editor/Resources/btnHighlight.Image.png`
      - [ ] `src/Greenshot.Editor/Resources/btnLine.Image.png`
      - [ ] `src/Greenshot.Editor/Resources/btnLineColor.Image.png`
      - [ ] `src/Greenshot.Editor/Resources/btnObfuscate.Image.png`
      - [ ] `src/Greenshot.Editor/Resources/btnPaste.Image.png`
      - [ ] `src/Greenshot.Editor/Resources/btnPrint.Image.png`
      - [ ] `src/Greenshot.Editor/Resources/btnRect.Image.png`
      - [ ] `src/Greenshot.Editor/Resources/btnRedo.Image.png`
      - [ ] `src/Greenshot.Editor/Resources/btnSave.Image.png`
      - [ ] `src/Greenshot.Editor/Resources/btnSettings.Image.png`
      - [ ] `src/Greenshot.Editor/Resources/btnText.Image.png`
      - [ ] `src/Greenshot.Editor/Resources/btnUndo.Image.png`
      - [ ] `src/Greenshot.Editor/Resources/closeToolStripMenuItem.Image.png`
      - [ ] `src/Greenshot.Editor/Resources/copyToolStripMenuItem.Image.png`
      - [ ] `src/Greenshot.Editor/Resources/CropHorizontal.Image.png`
      - [ ] `src/Greenshot.Editor/Resources/CropVertical.Image.png`
      - [ ] `src/Greenshot.Editor/Resources/cutToolStripMenuItem.Image.png`
      - [ ] `src/Greenshot.Editor/Resources/drawArrowToolStripMenuItem.Image.png`
      - [ ] `src/Greenshot.Editor/Resources/drawFreehandToolStripMenuItem.Image.png`
      - [ ] `src/Greenshot.Editor/Resources/drawLineToolStripMenuItem.Image.png`
      - [ ] `src/Greenshot.Editor/Resources/fontBoldButton.Image.png`
      - [ ] `src/Greenshot.Editor/Resources/fontItalicButton.Image.png`
      - [ ] `src/Greenshot.Editor/Resources/grayscaleHighlightMenuItem.Image.png`
      - [ ] `src/Greenshot.Editor/Resources/helpToolStripMenuItem1.Image.png`
      - [ ] `src/Greenshot.Editor/Resources/highlightModeButton.Image.png`
      - [ ] `src/Greenshot.Editor/Resources/magnifyMenuItem.Image.png`
      - [ ] `src/Greenshot.Editor/Resources/obfuscateModeButton.Image.png`
      - [ ] `src/Greenshot.Editor/Resources/pasteToolStripMenuItem.Image.png`
      - [ ] `src/Greenshot.Editor/Resources/pixelizeToolStripMenuItem.Image.png`
      - [ ] `src/Greenshot.Editor/Resources/preferencesToolStripMenuItem.Image.png`
      - [ ] `src/Greenshot.Editor/Resources/redoToolStripMenuItem.Image.png`
      - [ ] `src/Greenshot.Editor/Resources/removeObjectToolStripMenuItem.Image.png`
      - [ ] `src/Greenshot.Editor/Resources/rotateCcwToolstripButton.Image.png`
      - [ ] `src/Greenshot.Editor/Resources/rotateCwToolstripButton.Image.png`
      - [ ] `src/Greenshot.Editor/Resources/shadowButton.Image.png`
      - [ ] `src/Greenshot.Editor/Resources/textHighlightMenuItem.Image.png`
      - [ ] `src/Greenshot.Editor/Resources/toolStripSplitButton1.Image.png`
      - [ ] `src/Greenshot.Editor/Resources/undoToolStripMenuItem.Image.png`
      - [ ] `src/Greenshot.Editor/Resources/zoomActualSizeMenuItem.Image.png`
      - [ ] `src/Greenshot.Editor/Resources/zoomBestFitMenuItem.Image.png`
      - [ ] `src/Greenshot.Editor/Resources/zoomInMenuItem.Image.png`
      - [ ] `src/Greenshot.Editor/Resources/zoomOutMenuItem.Image.png`
      - [ ] `src/Greenshot.Editor/Resources/zoomStatusDropDownBtn.Image.png`
    - 📁 `src/Greenshot.Editor/Tabs/`
      - [ ] `src/Greenshot.Editor/Tabs/EditorTab.cs`
      - [ ] `src/Greenshot.Editor/Tabs/EditorTabDrag.cs`
      - [ ] `src/Greenshot.Editor/Tabs/EditorTabDragImage.cs`
      - [ ] `src/Greenshot.Editor/Tabs/EditorTabStrip.cs`
      - [ ] `src/Greenshot.Editor/Tabs/EditorTabStripAccessibleObject.cs`
    - 📁 `src/Greenshot.Editor/Views/`
      - [ ] `src/Greenshot.Editor/Views/ColorPickerWindow.xaml`
      - [ ] `src/Greenshot.Editor/Views/ColorPickerWindow.xaml.cs`
      - [ ] `src/Greenshot.Editor/Views/MovableShowColorWindow.xaml`
      - [ ] `src/Greenshot.Editor/Views/MovableShowColorWindow.xaml.cs`
      - [ ] `src/Greenshot.Editor/Views/TextObfuscationWindow.xaml`
      - [ ] `src/Greenshot.Editor/Views/TextObfuscationWindow.xaml.cs`
      - [ ] `src/Greenshot.Editor/Views/TornEdgeSettingsWindow.xaml`
      - [ ] `src/Greenshot.Editor/Views/TornEdgeSettingsWindow.xaml.cs`
  - 📁 `src/Greenshot.ImageSharpDrawing/`
    - [ ] `src/Greenshot.ImageSharpDrawing/Coverage.cs`
    - [ ] `src/Greenshot.ImageSharpDrawing/CutDrawing.cs`
    - [ ] `src/Greenshot.ImageSharpDrawing/FloatPixels.cs`
    - [ ] `src/Greenshot.ImageSharpDrawing/Greenshot.ImageSharpDrawing.csproj`
    - [ ] `src/Greenshot.ImageSharpDrawing/ImageValues.cs`
    - [ ] `src/Greenshot.ImageSharpDrawing/LinearColorEffects.cs`
    - [ ] `src/Greenshot.ImageSharpDrawing/Lines.cs`
    - [ ] `src/Greenshot.ImageSharpDrawing/MouseCursors.cs`
    - [ ] `src/Greenshot.ImageSharpDrawing/Painting.cs`
    - [ ] `src/Greenshot.ImageSharpDrawing/Pictures.cs`
    - [ ] `src/Greenshot.ImageSharpDrawing/RoomDrawing.cs`
    - [ ] `src/Greenshot.ImageSharpDrawing/Shapes.cs`
    - [ ] `src/Greenshot.ImageSharpDrawing/SpeechBubbles.cs`
    - [ ] `src/Greenshot.ImageSharpDrawing/Texts.cs`
  - 📁 `src/Greenshot.Mcp/`
    - [x] `src/Greenshot.Mcp/Greenshot.Mcp.csproj`
    - [x] `src/Greenshot.Mcp/GreenshotConnection.cs`
    - [x] `src/Greenshot.Mcp/GreenshotTools.cs`
    - [x] `src/Greenshot.Mcp/GreenshotWatch.cs`
    - [x] `src/Greenshot.Mcp/Program.cs`
    - [x] `src/Greenshot.Mcp/RecipeAuthoringTools.cs`
    - [x] `src/Greenshot.Mcp/RecipeTool.cs`
    - [x] `src/Greenshot.Mcp/RecipeToolSync.cs`
  - 📁 `src/Greenshot.Plugin.Atlassian/`
    - [x] `src/Greenshot.Plugin.Atlassian/AtlassianPlugin.cs`
    - [x] `src/Greenshot.Plugin.Atlassian/AtlassianSignIn.cs`
    - 📁 `src/Greenshot.Plugin.Atlassian/Confluence/`
      - 📁 `src/Greenshot.Plugin.Atlassian/Confluence/Api/`
        - [x] `src/Greenshot.Plugin.Atlassian/Confluence/Api/Confluence.cs`
        - [x] `src/Greenshot.Plugin.Atlassian/Confluence/Api/ConfluenceClient.cs`
        - [x] `src/Greenshot.Plugin.Atlassian/Confluence/Api/ConfluenceEntities.cs`
        - 📁 `src/Greenshot.Plugin.Atlassian/Confluence/Api/Entities/`
          - [x] `src/Greenshot.Plugin.Atlassian/Confluence/Api/Entities/Page.cs`
          - [x] `src/Greenshot.Plugin.Atlassian/Confluence/Api/Entities/Space.cs`
      - 📁 `src/Greenshot.Plugin.Atlassian/Confluence/Destinations/`
        - [x] `src/Greenshot.Plugin.Atlassian/Confluence/Destinations/ConfluenceDestination.cs`
      - [x] `src/Greenshot.Plugin.Atlassian/Confluence/IConfluenceConfiguration.cs`
      - [ ] `src/Greenshot.Plugin.Atlassian/Confluence/IConfluenceLanguage.cs`
      - [ ] `src/Greenshot.Plugin.Atlassian/Confluence/MIGRATION_NOTES.md`
      - 📁 `src/Greenshot.Plugin.Atlassian/Confluence/Recipes/`
        - [x] `src/Greenshot.Plugin.Atlassian/Confluence/Recipes/ConfluenceStep.cs`
      - 📁 `src/Greenshot.Plugin.Atlassian/Confluence/Views/`
        - [x] `src/Greenshot.Plugin.Atlassian/Confluence/Views/ConfluenceAttachmentExistsWindow.xaml`
        - [x] `src/Greenshot.Plugin.Atlassian/Confluence/Views/ConfluenceAttachmentExistsWindow.xaml.cs`
        - [x] `src/Greenshot.Plugin.Atlassian/Confluence/Views/ConfluenceConfigurationView.xaml`
        - [x] `src/Greenshot.Plugin.Atlassian/Confluence/Views/ConfluenceConfigurationView.xaml.cs`
        - [x] `src/Greenshot.Plugin.Atlassian/Confluence/Views/ConfluenceSearchPage.xaml`
        - [x] `src/Greenshot.Plugin.Atlassian/Confluence/Views/ConfluenceSearchPage.xaml.cs`
        - [x] `src/Greenshot.Plugin.Atlassian/Confluence/Views/ConfluenceTreePickerPage.xaml`
        - [x] `src/Greenshot.Plugin.Atlassian/Confluence/Views/ConfluenceTreePickerPage.xaml.cs`
        - [x] `src/Greenshot.Plugin.Atlassian/Confluence/Views/ConfluenceUploadWindow.xaml`
        - [x] `src/Greenshot.Plugin.Atlassian/Confluence/Views/ConfluenceUploadWindow.xaml.cs`
    - [ ] `src/Greenshot.Plugin.Atlassian/Greenshot.Plugin.Atlassian.csproj`
    - 📁 `src/Greenshot.Plugin.Atlassian/Images/`
      - [ ] `src/Greenshot.Plugin.Atlassian/Images/Confluence.ico`
      - [ ] `src/Greenshot.Plugin.Atlassian/Images/Jira.png`
    - 📁 `src/Greenshot.Plugin.Atlassian/Jira/`
      - 📁 `src/Greenshot.Plugin.Atlassian/Jira/Api/`
        - [x] `src/Greenshot.Plugin.Atlassian/Jira/Api/JiraClient.cs`
        - [x] `src/Greenshot.Plugin.Atlassian/Jira/Api/JiraConnector.cs`
        - [ ] `src/Greenshot.Plugin.Atlassian/Jira/Api/JiraDetails.cs`
        - [ ] `src/Greenshot.Plugin.Atlassian/Jira/Api/JiraEntities.cs`
      - 📁 `src/Greenshot.Plugin.Atlassian/Jira/Destinations/`
        - [x] `src/Greenshot.Plugin.Atlassian/Jira/Destinations/JiraDestination.cs`
      - [x] `src/Greenshot.Plugin.Atlassian/Jira/IJiraConfiguration.cs`
      - [ ] `src/Greenshot.Plugin.Atlassian/Jira/IJiraLanguage.cs`
      - 📁 `src/Greenshot.Plugin.Atlassian/Jira/Monitoring/`
        - [ ] `src/Greenshot.Plugin.Atlassian/Jira/Monitoring/JiraEventArgs.cs`
        - [ ] `src/Greenshot.Plugin.Atlassian/Jira/Monitoring/JiraEventTypes.cs`
        - [x] `src/Greenshot.Plugin.Atlassian/Jira/Monitoring/JiraMonitor.cs`
      - 📁 `src/Greenshot.Plugin.Atlassian/Jira/Recipes/`
        - [x] `src/Greenshot.Plugin.Atlassian/Jira/Recipes/JiraStep.cs`
      - 📁 `src/Greenshot.Plugin.Atlassian/Jira/Views/`
        - [x] `src/Greenshot.Plugin.Atlassian/Jira/Views/JiraConfigurationView.xaml`
        - [x] `src/Greenshot.Plugin.Atlassian/Jira/Views/JiraConfigurationView.xaml.cs`
        - [x] `src/Greenshot.Plugin.Atlassian/Jira/Views/JiraUploadWindow.xaml`
        - [x] `src/Greenshot.Plugin.Atlassian/Jira/Views/JiraUploadWindow.xaml.cs`
    - 📁 `src/Greenshot.Plugin.Atlassian/Languages/`
      - [ ] `src/Greenshot.Plugin.Atlassian/Languages/greenshot.atlassian.ar-SY.ini`
      - [ ] `src/Greenshot.Plugin.Atlassian/Languages/greenshot.atlassian.ca-CA.ini`
      - [ ] `src/Greenshot.Plugin.Atlassian/Languages/greenshot.atlassian.cs-CZ.ini`
      - [ ] `src/Greenshot.Plugin.Atlassian/Languages/greenshot.atlassian.da-DK.ini`
      - [ ] `src/Greenshot.Plugin.Atlassian/Languages/greenshot.atlassian.de-DE.ini`
      - [ ] `src/Greenshot.Plugin.Atlassian/Languages/greenshot.atlassian.de-x-franconia.ini`
      - [ ] `src/Greenshot.Plugin.Atlassian/Languages/greenshot.atlassian.el-GR.ini`
      - [ ] `src/Greenshot.Plugin.Atlassian/Languages/greenshot.atlassian.en-US.ini`
      - [ ] `src/Greenshot.Plugin.Atlassian/Languages/greenshot.atlassian.es-ES.ini`
      - [ ] `src/Greenshot.Plugin.Atlassian/Languages/greenshot.atlassian.et-EE.ini`
      - [ ] `src/Greenshot.Plugin.Atlassian/Languages/greenshot.atlassian.fa-IR.ini`
      - [ ] `src/Greenshot.Plugin.Atlassian/Languages/greenshot.atlassian.fi-FI.ini`
      - [ ] `src/Greenshot.Plugin.Atlassian/Languages/greenshot.atlassian.fr-FR.ini`
      - [ ] `src/Greenshot.Plugin.Atlassian/Languages/greenshot.atlassian.fr-QC.ini`
      - [ ] `src/Greenshot.Plugin.Atlassian/Languages/greenshot.atlassian.he-IL.ini`
      - [ ] `src/Greenshot.Plugin.Atlassian/Languages/greenshot.atlassian.hu-HU.ini`
      - [ ] `src/Greenshot.Plugin.Atlassian/Languages/greenshot.atlassian.id-ID.ini`
      - [ ] `src/Greenshot.Plugin.Atlassian/Languages/greenshot.atlassian.it-IT.ini`
      - [ ] `src/Greenshot.Plugin.Atlassian/Languages/greenshot.atlassian.ja-JP.ini`
      - [ ] `src/Greenshot.Plugin.Atlassian/Languages/greenshot.atlassian.kab-DZ.ini`
      - [ ] `src/Greenshot.Plugin.Atlassian/Languages/greenshot.atlassian.ko-KR.ini`
      - [ ] `src/Greenshot.Plugin.Atlassian/Languages/greenshot.atlassian.lt-LT.ini`
      - [ ] `src/Greenshot.Plugin.Atlassian/Languages/greenshot.atlassian.lv-LV.ini`
      - [ ] `src/Greenshot.Plugin.Atlassian/Languages/greenshot.atlassian.nl-NL.ini`
      - [ ] `src/Greenshot.Plugin.Atlassian/Languages/greenshot.atlassian.nn-NO.ini`
      - [ ] `src/Greenshot.Plugin.Atlassian/Languages/greenshot.atlassian.pl-PL.ini`
      - [ ] `src/Greenshot.Plugin.Atlassian/Languages/greenshot.atlassian.pt-BR.ini`
      - [ ] `src/Greenshot.Plugin.Atlassian/Languages/greenshot.atlassian.pt-PT.ini`
      - [ ] `src/Greenshot.Plugin.Atlassian/Languages/greenshot.atlassian.ro-RO.ini`
      - [ ] `src/Greenshot.Plugin.Atlassian/Languages/greenshot.atlassian.ru-RU.ini`
      - [ ] `src/Greenshot.Plugin.Atlassian/Languages/greenshot.atlassian.sk-SK.ini`
      - [ ] `src/Greenshot.Plugin.Atlassian/Languages/greenshot.atlassian.sl-SI.ini`
      - [ ] `src/Greenshot.Plugin.Atlassian/Languages/greenshot.atlassian.sr-RS.ini`
      - [ ] `src/Greenshot.Plugin.Atlassian/Languages/greenshot.atlassian.sv-SE.ini`
      - [ ] `src/Greenshot.Plugin.Atlassian/Languages/greenshot.atlassian.tr-TR.ini`
      - [ ] `src/Greenshot.Plugin.Atlassian/Languages/greenshot.atlassian.uk-UA.ini`
      - [ ] `src/Greenshot.Plugin.Atlassian/Languages/greenshot.atlassian.va-VA.ini`
      - [ ] `src/Greenshot.Plugin.Atlassian/Languages/greenshot.atlassian.vi-VN.ini`
      - [ ] `src/Greenshot.Plugin.Atlassian/Languages/greenshot.atlassian.zh-CN.ini`
      - [ ] `src/Greenshot.Plugin.Atlassian/Languages/greenshot.atlassian.zh-TW.ini`
    - 📁 `src/Greenshot.Plugin.Atlassian/Properties/`
      - [ ] `src/Greenshot.Plugin.Atlassian/Properties/AssemblyInfo.cs`
    - 📁 `src/Greenshot.Plugin.Atlassian/Views/`
      - [x] `src/Greenshot.Plugin.Atlassian/Views/AtlassianConfigurationView.xaml`
      - [x] `src/Greenshot.Plugin.Atlassian/Views/AtlassianConfigurationView.xaml.cs`
      - [x] `src/Greenshot.Plugin.Atlassian/Views/AtlassianSettingsViewModel.cs`
  - 📁 `src/Greenshot.Plugin.Box/`
    - 📁 `src/Greenshot.Plugin.Box/Api/`
      - [x] `src/Greenshot.Plugin.Box/Api/BoxEntities.cs`
      - [x] `src/Greenshot.Plugin.Box/Api/BoxUtils.cs`
    - [x] `src/Greenshot.Plugin.Box/BoxConfigurationImpl.cs`
    - [x] `src/Greenshot.Plugin.Box/BoxPlugin.cs`
    - 📁 `src/Greenshot.Plugin.Box/Destinations/`
      - [x] `src/Greenshot.Plugin.Box/Destinations/BoxDestination.cs`
    - [x] `src/Greenshot.Plugin.Box/Greenshot.Plugin.Box.Credentials.template`
    - [ ] `src/Greenshot.Plugin.Box/Greenshot.Plugin.Box.csproj`
    - [x] `src/Greenshot.Plugin.Box/IBoxConfiguration.cs`
    - [ ] `src/Greenshot.Plugin.Box/IBoxLanguage.cs`
    - 📁 `src/Greenshot.Plugin.Box/Images/`
      - [ ] `src/Greenshot.Plugin.Box/Images/Box.png`
    - 📁 `src/Greenshot.Plugin.Box/Languages/`
      - [ ] `src/Greenshot.Plugin.Box/Languages/greenshot.box.ar-SY.ini`
      - [ ] `src/Greenshot.Plugin.Box/Languages/greenshot.box.ca-CA.ini`
      - [ ] `src/Greenshot.Plugin.Box/Languages/greenshot.box.cs-CZ.ini`
      - [ ] `src/Greenshot.Plugin.Box/Languages/greenshot.box.da-DK.ini`
      - [ ] `src/Greenshot.Plugin.Box/Languages/greenshot.box.de-DE.ini`
      - [ ] `src/Greenshot.Plugin.Box/Languages/greenshot.box.de-x-franconia.ini`
      - [ ] `src/Greenshot.Plugin.Box/Languages/greenshot.box.el-GR.ini`
      - [ ] `src/Greenshot.Plugin.Box/Languages/greenshot.box.en-US.ini`
      - [ ] `src/Greenshot.Plugin.Box/Languages/greenshot.box.es-ES.ini`
      - [ ] `src/Greenshot.Plugin.Box/Languages/greenshot.box.et-EE.ini`
      - [ ] `src/Greenshot.Plugin.Box/Languages/greenshot.box.fa-IR.ini`
      - [ ] `src/Greenshot.Plugin.Box/Languages/greenshot.box.fi-FI.ini`
      - [ ] `src/Greenshot.Plugin.Box/Languages/greenshot.box.fr-FR.ini`
      - [ ] `src/Greenshot.Plugin.Box/Languages/greenshot.box.fr-QC.ini`
      - [ ] `src/Greenshot.Plugin.Box/Languages/greenshot.box.he-IL.ini`
      - [ ] `src/Greenshot.Plugin.Box/Languages/greenshot.box.hu-HU.ini`
      - [ ] `src/Greenshot.Plugin.Box/Languages/greenshot.box.id-ID.ini`
      - [ ] `src/Greenshot.Plugin.Box/Languages/greenshot.box.it-IT.ini`
      - [ ] `src/Greenshot.Plugin.Box/Languages/greenshot.box.ja-JP.ini`
      - [ ] `src/Greenshot.Plugin.Box/Languages/greenshot.box.kab-DZ.ini`
      - [ ] `src/Greenshot.Plugin.Box/Languages/greenshot.box.ko-KR.ini`
      - [ ] `src/Greenshot.Plugin.Box/Languages/greenshot.box.lt-LT.ini`
      - [ ] `src/Greenshot.Plugin.Box/Languages/greenshot.box.lv-LV.ini`
      - [ ] `src/Greenshot.Plugin.Box/Languages/greenshot.box.nl-NL.ini`
      - [ ] `src/Greenshot.Plugin.Box/Languages/greenshot.box.nn-NO.ini`
      - [ ] `src/Greenshot.Plugin.Box/Languages/greenshot.box.pl-PL.ini`
      - [ ] `src/Greenshot.Plugin.Box/Languages/greenshot.box.pt-BR.ini`
      - [ ] `src/Greenshot.Plugin.Box/Languages/greenshot.box.pt-PT.ini`
      - [ ] `src/Greenshot.Plugin.Box/Languages/greenshot.box.ro-RO.ini`
      - [ ] `src/Greenshot.Plugin.Box/Languages/greenshot.box.ru-RU.ini`
      - [ ] `src/Greenshot.Plugin.Box/Languages/greenshot.box.sk-SK.ini`
      - [ ] `src/Greenshot.Plugin.Box/Languages/greenshot.box.sl-SI.ini`
      - [ ] `src/Greenshot.Plugin.Box/Languages/greenshot.box.sr-RS.ini`
      - [ ] `src/Greenshot.Plugin.Box/Languages/greenshot.box.sv-SE.ini`
      - [ ] `src/Greenshot.Plugin.Box/Languages/greenshot.box.tr-TR.ini`
      - [ ] `src/Greenshot.Plugin.Box/Languages/greenshot.box.uk-UA.ini`
      - [ ] `src/Greenshot.Plugin.Box/Languages/greenshot.box.va-VA.ini`
      - [ ] `src/Greenshot.Plugin.Box/Languages/greenshot.box.vi-VN.ini`
      - [ ] `src/Greenshot.Plugin.Box/Languages/greenshot.box.zh-CN.ini`
      - [ ] `src/Greenshot.Plugin.Box/Languages/greenshot.box.zh-TW.ini`
    - 📁 `src/Greenshot.Plugin.Box/Properties/`
      - [ ] `src/Greenshot.Plugin.Box/Properties/AssemblyInfo.cs`
    - 📁 `src/Greenshot.Plugin.Box/Recipes/`
      - [x] `src/Greenshot.Plugin.Box/Recipes/BoxStep.cs`
    - 📁 `src/Greenshot.Plugin.Box/Views/`
      - [x] `src/Greenshot.Plugin.Box/Views/BoxConfigurationView.xaml`
      - [x] `src/Greenshot.Plugin.Box/Views/BoxConfigurationView.xaml.cs`
  - 📁 `src/Greenshot.Plugin.Collage/`
    - [ ] `src/Greenshot.Plugin.Collage/CollageExport.cs`
    - [ ] `src/Greenshot.Plugin.Collage/CollagePlugin.cs`
    - 📁 `src/Greenshot.Plugin.Collage/Destinations/`
      - [ ] `src/Greenshot.Plugin.Collage/Destinations/CollageDestination.cs`
      - [ ] `src/Greenshot.Plugin.Collage/Destinations/CollageIconProvider.cs`
    - 📁 `src/Greenshot.Plugin.Collage/Files/`
      - [ ] `src/Greenshot.Plugin.Collage/Files/CollageFile.cs`
      - [ ] `src/Greenshot.Plugin.Collage/Files/CollageFileOpener.cs`
    - [ ] `src/Greenshot.Plugin.Collage/Greenshot.Plugin.Collage.csproj`
    - [ ] `src/Greenshot.Plugin.Collage/ICollageConfiguration.cs`
    - [ ] `src/Greenshot.Plugin.Collage/ICollageLanguage.cs`
    - 📁 `src/Greenshot.Plugin.Collage/Languages/`
      - [ ] `src/Greenshot.Plugin.Collage/Languages/greenshot.collage.ar-SY.ini`
      - [ ] `src/Greenshot.Plugin.Collage/Languages/greenshot.collage.ca-CA.ini`
      - [ ] `src/Greenshot.Plugin.Collage/Languages/greenshot.collage.cs-CZ.ini`
      - [ ] `src/Greenshot.Plugin.Collage/Languages/greenshot.collage.da-DK.ini`
      - [ ] `src/Greenshot.Plugin.Collage/Languages/greenshot.collage.de-DE.ini`
      - [ ] `src/Greenshot.Plugin.Collage/Languages/greenshot.collage.de-x-franconia.ini`
      - [ ] `src/Greenshot.Plugin.Collage/Languages/greenshot.collage.el-GR.ini`
      - [ ] `src/Greenshot.Plugin.Collage/Languages/greenshot.collage.en-US.ini`
      - [ ] `src/Greenshot.Plugin.Collage/Languages/greenshot.collage.es-ES.ini`
      - [ ] `src/Greenshot.Plugin.Collage/Languages/greenshot.collage.et-EE.ini`
      - [ ] `src/Greenshot.Plugin.Collage/Languages/greenshot.collage.fa-IR.ini`
      - [ ] `src/Greenshot.Plugin.Collage/Languages/greenshot.collage.fi-FI.ini`
      - [ ] `src/Greenshot.Plugin.Collage/Languages/greenshot.collage.fr-FR.ini`
      - [ ] `src/Greenshot.Plugin.Collage/Languages/greenshot.collage.fr-QC.ini`
      - [ ] `src/Greenshot.Plugin.Collage/Languages/greenshot.collage.he-IL.ini`
      - [ ] `src/Greenshot.Plugin.Collage/Languages/greenshot.collage.hu-HU.ini`
      - [ ] `src/Greenshot.Plugin.Collage/Languages/greenshot.collage.id-ID.ini`
      - [ ] `src/Greenshot.Plugin.Collage/Languages/greenshot.collage.it-IT.ini`
      - [ ] `src/Greenshot.Plugin.Collage/Languages/greenshot.collage.ja-JP.ini`
      - [ ] `src/Greenshot.Plugin.Collage/Languages/greenshot.collage.kab-DZ.ini`
      - [ ] `src/Greenshot.Plugin.Collage/Languages/greenshot.collage.ko-KR.ini`
      - [ ] `src/Greenshot.Plugin.Collage/Languages/greenshot.collage.lt-LT.ini`
      - [ ] `src/Greenshot.Plugin.Collage/Languages/greenshot.collage.lv-LV.ini`
      - [ ] `src/Greenshot.Plugin.Collage/Languages/greenshot.collage.nl-NL.ini`
      - [ ] `src/Greenshot.Plugin.Collage/Languages/greenshot.collage.nn-NO.ini`
      - [ ] `src/Greenshot.Plugin.Collage/Languages/greenshot.collage.pl-PL.ini`
      - [ ] `src/Greenshot.Plugin.Collage/Languages/greenshot.collage.pt-BR.ini`
      - [ ] `src/Greenshot.Plugin.Collage/Languages/greenshot.collage.pt-PT.ini`
      - [ ] `src/Greenshot.Plugin.Collage/Languages/greenshot.collage.ro-RO.ini`
      - [ ] `src/Greenshot.Plugin.Collage/Languages/greenshot.collage.ru-RU.ini`
      - [ ] `src/Greenshot.Plugin.Collage/Languages/greenshot.collage.sk-SK.ini`
      - [ ] `src/Greenshot.Plugin.Collage/Languages/greenshot.collage.sl-SI.ini`
      - [ ] `src/Greenshot.Plugin.Collage/Languages/greenshot.collage.sr-RS.ini`
      - [ ] `src/Greenshot.Plugin.Collage/Languages/greenshot.collage.sv-SE.ini`
      - [ ] `src/Greenshot.Plugin.Collage/Languages/greenshot.collage.tr-TR.ini`
      - [ ] `src/Greenshot.Plugin.Collage/Languages/greenshot.collage.uk-UA.ini`
      - [ ] `src/Greenshot.Plugin.Collage/Languages/greenshot.collage.va-VA.ini`
      - [ ] `src/Greenshot.Plugin.Collage/Languages/greenshot.collage.vi-VN.ini`
      - [ ] `src/Greenshot.Plugin.Collage/Languages/greenshot.collage.zh-CN.ini`
      - [ ] `src/Greenshot.Plugin.Collage/Languages/greenshot.collage.zh-TW.ini`
    - 📁 `src/Greenshot.Plugin.Collage/Layouts/`
      - [ ] `src/Greenshot.Plugin.Collage/Layouts/CollageCell.cs`
      - [ ] `src/Greenshot.Plugin.Collage/Layouts/CollageFrame.cs`
      - [ ] `src/Greenshot.Plugin.Collage/Layouts/CollageFreeformView.cs`
      - [ ] `src/Greenshot.Plugin.Collage/Layouts/CollageGeometry.cs`
      - [ ] `src/Greenshot.Plugin.Collage/Layouts/CollageLayout.cs`
      - [ ] `src/Greenshot.Plugin.Collage/Layouts/CollageLayouts.cs`
      - [ ] `src/Greenshot.Plugin.Collage/Layouts/CollageOptimizer.cs`
      - [ ] `src/Greenshot.Plugin.Collage/Layouts/CollageShapeArrangement.cs`
      - [ ] `src/Greenshot.Plugin.Collage/Layouts/CollageSizing.cs`
      - [ ] `src/Greenshot.Plugin.Collage/Layouts/CollageSmartLayout.cs`
      - [ ] `src/Greenshot.Plugin.Collage/Layouts/CollageSnapping.cs`
    - 📁 `src/Greenshot.Plugin.Collage/Properties/`
      - [ ] `src/Greenshot.Plugin.Collage/Properties/AssemblyInfo.cs`
    - 📁 `src/Greenshot.Plugin.Collage/Recipes/`
      - [ ] `src/Greenshot.Plugin.Collage/Recipes/CollageRecipes.cs`
      - [ ] `src/Greenshot.Plugin.Collage/Recipes/CollageStep.cs`
    - 📁 `src/Greenshot.Plugin.Collage/Rendering/`
      - [ ] `src/Greenshot.Plugin.Collage/Rendering/CollageBorders.cs`
      - [ ] `src/Greenshot.Plugin.Collage/Rendering/CollageEffects.cs`
      - [ ] `src/Greenshot.Plugin.Collage/Rendering/CollageImages.cs`
      - [ ] `src/Greenshot.Plugin.Collage/Rendering/CollageRenderer.cs`
      - [ ] `src/Greenshot.Plugin.Collage/Rendering/CollageShapes.cs`
      - [ ] `src/Greenshot.Plugin.Collage/Rendering/CollageText.cs`
    - 📁 `src/Greenshot.Plugin.Collage/ViewModels/`
      - [ ] `src/Greenshot.Plugin.Collage/ViewModels/CollageCellViewModel.cs`
      - [ ] `src/Greenshot.Plugin.Collage/ViewModels/CollageDividerViewModel.cs`
      - [ ] `src/Greenshot.Plugin.Collage/ViewModels/CollageImageViewModel.cs`
      - [ ] `src/Greenshot.Plugin.Collage/ViewModels/CollageLayoutViewModel.cs`
      - [ ] `src/Greenshot.Plugin.Collage/ViewModels/CollageMemento.cs`
      - [ ] `src/Greenshot.Plugin.Collage/ViewModels/CollagePlacement.cs`
      - [ ] `src/Greenshot.Plugin.Collage/ViewModels/CollageSnapGuide.cs`
      - [ ] `src/Greenshot.Plugin.Collage/ViewModels/CollageViewModel.cs`
      - [ ] `src/Greenshot.Plugin.Collage/ViewModels/ObservableObject.cs`
    - 📁 `src/Greenshot.Plugin.Collage/Views/`
      - [ ] `src/Greenshot.Plugin.Collage/Views/CollageIcons.cs`
      - [ ] `src/Greenshot.Plugin.Collage/Views/CollageSettingsView.xaml`
      - [ ] `src/Greenshot.Plugin.Collage/Views/CollageSettingsView.xaml.cs`
      - [ ] `src/Greenshot.Plugin.Collage/Views/CollageWindow.xaml`
      - [ ] `src/Greenshot.Plugin.Collage/Views/CollageWindow.xaml.cs`
  - 📁 `src/Greenshot.Plugin.CustomUploader/`
    - [ ] `src/Greenshot.Plugin.CustomUploader/CustomUploaderConfigurationImpl.cs`
    - [x] `src/Greenshot.Plugin.CustomUploader/CustomUploaderPlugin.cs`
    - 📁 `src/Greenshot.Plugin.CustomUploader/Destinations/`
      - [x] `src/Greenshot.Plugin.CustomUploader/Destinations/CustomUploaderDestination.cs`
      - [ ] `src/Greenshot.Plugin.CustomUploader/Destinations/CustomUploaderIconProvider.cs`
    - [ ] `src/Greenshot.Plugin.CustomUploader/Greenshot.Plugin.CustomUploader.csproj`
    - [ ] `src/Greenshot.Plugin.CustomUploader/ICustomUploaderConfiguration.cs`
    - [ ] `src/Greenshot.Plugin.CustomUploader/ICustomUploaderLanguage.cs`
    - 📁 `src/Greenshot.Plugin.CustomUploader/Images/`
      - [ ] `src/Greenshot.Plugin.CustomUploader/Images/Upload.png`
    - 📁 `src/Greenshot.Plugin.CustomUploader/Languages/`
      - [ ] `src/Greenshot.Plugin.CustomUploader/Languages/greenshot.customuploader.ar-SY.ini`
      - [ ] `src/Greenshot.Plugin.CustomUploader/Languages/greenshot.customuploader.ca-CA.ini`
      - [ ] `src/Greenshot.Plugin.CustomUploader/Languages/greenshot.customuploader.cs-CZ.ini`
      - [ ] `src/Greenshot.Plugin.CustomUploader/Languages/greenshot.customuploader.da-DK.ini`
      - [ ] `src/Greenshot.Plugin.CustomUploader/Languages/greenshot.customuploader.de-DE.ini`
      - [ ] `src/Greenshot.Plugin.CustomUploader/Languages/greenshot.customuploader.de-x-franconia.ini`
      - [ ] `src/Greenshot.Plugin.CustomUploader/Languages/greenshot.customuploader.el-GR.ini`
      - [ ] `src/Greenshot.Plugin.CustomUploader/Languages/greenshot.customuploader.en-US.ini`
      - [ ] `src/Greenshot.Plugin.CustomUploader/Languages/greenshot.customuploader.es-ES.ini`
      - [ ] `src/Greenshot.Plugin.CustomUploader/Languages/greenshot.customuploader.et-EE.ini`
      - [ ] `src/Greenshot.Plugin.CustomUploader/Languages/greenshot.customuploader.fa-IR.ini`
      - [ ] `src/Greenshot.Plugin.CustomUploader/Languages/greenshot.customuploader.fi-FI.ini`
      - [ ] `src/Greenshot.Plugin.CustomUploader/Languages/greenshot.customuploader.fr-FR.ini`
      - [ ] `src/Greenshot.Plugin.CustomUploader/Languages/greenshot.customuploader.fr-QC.ini`
      - [ ] `src/Greenshot.Plugin.CustomUploader/Languages/greenshot.customuploader.he-IL.ini`
      - [ ] `src/Greenshot.Plugin.CustomUploader/Languages/greenshot.customuploader.hu-HU.ini`
      - [ ] `src/Greenshot.Plugin.CustomUploader/Languages/greenshot.customuploader.id-ID.ini`
      - [ ] `src/Greenshot.Plugin.CustomUploader/Languages/greenshot.customuploader.it-IT.ini`
      - [ ] `src/Greenshot.Plugin.CustomUploader/Languages/greenshot.customuploader.ja-JP.ini`
      - [ ] `src/Greenshot.Plugin.CustomUploader/Languages/greenshot.customuploader.kab-DZ.ini`
      - [ ] `src/Greenshot.Plugin.CustomUploader/Languages/greenshot.customuploader.ko-KR.ini`
      - [ ] `src/Greenshot.Plugin.CustomUploader/Languages/greenshot.customuploader.lt-LT.ini`
      - [ ] `src/Greenshot.Plugin.CustomUploader/Languages/greenshot.customuploader.lv-LV.ini`
      - [ ] `src/Greenshot.Plugin.CustomUploader/Languages/greenshot.customuploader.nl-NL.ini`
      - [ ] `src/Greenshot.Plugin.CustomUploader/Languages/greenshot.customuploader.nn-NO.ini`
      - [ ] `src/Greenshot.Plugin.CustomUploader/Languages/greenshot.customuploader.pl-PL.ini`
      - [ ] `src/Greenshot.Plugin.CustomUploader/Languages/greenshot.customuploader.pt-BR.ini`
      - [ ] `src/Greenshot.Plugin.CustomUploader/Languages/greenshot.customuploader.pt-PT.ini`
      - [ ] `src/Greenshot.Plugin.CustomUploader/Languages/greenshot.customuploader.ro-RO.ini`
      - [ ] `src/Greenshot.Plugin.CustomUploader/Languages/greenshot.customuploader.ru-RU.ini`
      - [ ] `src/Greenshot.Plugin.CustomUploader/Languages/greenshot.customuploader.sk-SK.ini`
      - [ ] `src/Greenshot.Plugin.CustomUploader/Languages/greenshot.customuploader.sl-SI.ini`
      - [ ] `src/Greenshot.Plugin.CustomUploader/Languages/greenshot.customuploader.sr-RS.ini`
      - [ ] `src/Greenshot.Plugin.CustomUploader/Languages/greenshot.customuploader.sv-SE.ini`
      - [ ] `src/Greenshot.Plugin.CustomUploader/Languages/greenshot.customuploader.tr-TR.ini`
      - [ ] `src/Greenshot.Plugin.CustomUploader/Languages/greenshot.customuploader.uk-UA.ini`
      - [ ] `src/Greenshot.Plugin.CustomUploader/Languages/greenshot.customuploader.va-VA.ini`
      - [ ] `src/Greenshot.Plugin.CustomUploader/Languages/greenshot.customuploader.vi-VN.ini`
      - [ ] `src/Greenshot.Plugin.CustomUploader/Languages/greenshot.customuploader.zh-CN.ini`
      - [ ] `src/Greenshot.Plugin.CustomUploader/Languages/greenshot.customuploader.zh-TW.ini`
    - 📁 `src/Greenshot.Plugin.CustomUploader/Properties/`
      - [ ] `src/Greenshot.Plugin.CustomUploader/Properties/AssemblyInfo.cs`
    - 📁 `src/Greenshot.Plugin.CustomUploader/Recipes/`
      - [x] `src/Greenshot.Plugin.CustomUploader/Recipes/CustomUploaderStep.cs`
    - [ ] `src/Greenshot.Plugin.CustomUploader/ServiceIcon.cs`
    - 📁 `src/Greenshot.Plugin.CustomUploader/Sxcu/`
      - [ ] `src/Greenshot.Plugin.CustomUploader/Sxcu/PlaceholderSyntax.cs`
      - [x] `src/Greenshot.Plugin.CustomUploader/Sxcu/UploaderDefinition.cs`
      - [x] `src/Greenshot.Plugin.CustomUploader/Sxcu/UploaderFile.cs`
      - [ ] `src/Greenshot.Plugin.CustomUploader/Sxcu/UploaderFileException.cs`
      - [x] `src/Greenshot.Plugin.CustomUploader/Sxcu/UploaderRequest.cs`
      - [ ] `src/Greenshot.Plugin.CustomUploader/Sxcu/UploaderResponse.cs`
    - [x] `src/Greenshot.Plugin.CustomUploader/UploaderStore.cs`
    - 📁 `src/Greenshot.Plugin.CustomUploader/ViewModels/`
      - [x] `src/Greenshot.Plugin.CustomUploader/ViewModels/CustomUploaderSettingsViewModel.cs`
    - 📁 `src/Greenshot.Plugin.CustomUploader/Views/`
      - [ ] `src/Greenshot.Plugin.CustomUploader/Views/CustomUploaderSettingsView.xaml`
      - [x] `src/Greenshot.Plugin.CustomUploader/Views/CustomUploaderSettingsView.xaml.cs`
      - [ ] `src/Greenshot.Plugin.CustomUploader/Views/UploaderValuesWindow.xaml`
      - [ ] `src/Greenshot.Plugin.CustomUploader/Views/UploaderValuesWindow.xaml.cs`
  - 📁 `src/Greenshot.Plugin.Dropbox/`
    - 📁 `src/Greenshot.Plugin.Dropbox/Api/`
      - [x] `src/Greenshot.Plugin.Dropbox/Api/DropboxUtils.cs`
    - 📁 `src/Greenshot.Plugin.Dropbox/Destinations/`
      - [x] `src/Greenshot.Plugin.Dropbox/Destinations/DropboxDestination.cs`
    - [x] `src/Greenshot.Plugin.Dropbox/DropboxConfigurationImpl.cs`
    - [x] `src/Greenshot.Plugin.Dropbox/DropboxPlugin.cs`
    - [x] `src/Greenshot.Plugin.Dropbox/Greenshot.Plugin.Dropbox.Credentials.template`
    - [ ] `src/Greenshot.Plugin.Dropbox/Greenshot.Plugin.Dropbox.csproj`
    - [x] `src/Greenshot.Plugin.Dropbox/IDropboxConfiguration.cs`
    - [ ] `src/Greenshot.Plugin.Dropbox/IDropboxLanguage.cs`
    - 📁 `src/Greenshot.Plugin.Dropbox/Images/`
      - [ ] `src/Greenshot.Plugin.Dropbox/Images/Dropbox.gif`
      - [ ] `src/Greenshot.Plugin.Dropbox/Images/Dropbox.png`
    - 📁 `src/Greenshot.Plugin.Dropbox/Languages/`
      - [ ] `src/Greenshot.Plugin.Dropbox/Languages/greenshot.dropbox.ar-SY.ini`
      - [ ] `src/Greenshot.Plugin.Dropbox/Languages/greenshot.dropbox.ca-CA.ini`
      - [ ] `src/Greenshot.Plugin.Dropbox/Languages/greenshot.dropbox.cs-CZ.ini`
      - [ ] `src/Greenshot.Plugin.Dropbox/Languages/greenshot.dropbox.da-DK.ini`
      - [ ] `src/Greenshot.Plugin.Dropbox/Languages/greenshot.dropbox.de-DE.ini`
      - [ ] `src/Greenshot.Plugin.Dropbox/Languages/greenshot.dropbox.de-x-franconia.ini`
      - [ ] `src/Greenshot.Plugin.Dropbox/Languages/greenshot.dropbox.el-GR.ini`
      - [ ] `src/Greenshot.Plugin.Dropbox/Languages/greenshot.dropbox.en-US.ini`
      - [ ] `src/Greenshot.Plugin.Dropbox/Languages/greenshot.dropbox.es-ES.ini`
      - [ ] `src/Greenshot.Plugin.Dropbox/Languages/greenshot.dropbox.et-EE.ini`
      - [ ] `src/Greenshot.Plugin.Dropbox/Languages/greenshot.dropbox.fa-IR.ini`
      - [ ] `src/Greenshot.Plugin.Dropbox/Languages/greenshot.dropbox.fi-FI.ini`
      - [ ] `src/Greenshot.Plugin.Dropbox/Languages/greenshot.dropbox.fr-FR.ini`
      - [ ] `src/Greenshot.Plugin.Dropbox/Languages/greenshot.dropbox.fr-QC.ini`
      - [ ] `src/Greenshot.Plugin.Dropbox/Languages/greenshot.dropbox.he-IL.ini`
      - [ ] `src/Greenshot.Plugin.Dropbox/Languages/greenshot.dropbox.hu-HU.ini`
      - [ ] `src/Greenshot.Plugin.Dropbox/Languages/greenshot.dropbox.id-ID.ini`
      - [ ] `src/Greenshot.Plugin.Dropbox/Languages/greenshot.dropbox.it-IT.ini`
      - [ ] `src/Greenshot.Plugin.Dropbox/Languages/greenshot.dropbox.ja-JP.ini`
      - [ ] `src/Greenshot.Plugin.Dropbox/Languages/greenshot.dropbox.kab-DZ.ini`
      - [ ] `src/Greenshot.Plugin.Dropbox/Languages/greenshot.dropbox.ko-KR.ini`
      - [ ] `src/Greenshot.Plugin.Dropbox/Languages/greenshot.dropbox.lt-LT.ini`
      - [ ] `src/Greenshot.Plugin.Dropbox/Languages/greenshot.dropbox.lv-LV.ini`
      - [ ] `src/Greenshot.Plugin.Dropbox/Languages/greenshot.dropbox.nl-NL.ini`
      - [ ] `src/Greenshot.Plugin.Dropbox/Languages/greenshot.dropbox.nn-NO.ini`
      - [ ] `src/Greenshot.Plugin.Dropbox/Languages/greenshot.dropbox.pl-PL.ini`
      - [ ] `src/Greenshot.Plugin.Dropbox/Languages/greenshot.dropbox.pt-BR.ini`
      - [ ] `src/Greenshot.Plugin.Dropbox/Languages/greenshot.dropbox.pt-PT.ini`
      - [ ] `src/Greenshot.Plugin.Dropbox/Languages/greenshot.dropbox.ro-RO.ini`
      - [ ] `src/Greenshot.Plugin.Dropbox/Languages/greenshot.dropbox.ru-RU.ini`
      - [ ] `src/Greenshot.Plugin.Dropbox/Languages/greenshot.dropbox.sk-SK.ini`
      - [ ] `src/Greenshot.Plugin.Dropbox/Languages/greenshot.dropbox.sl-SI.ini`
      - [ ] `src/Greenshot.Plugin.Dropbox/Languages/greenshot.dropbox.sr-RS.ini`
      - [ ] `src/Greenshot.Plugin.Dropbox/Languages/greenshot.dropbox.sv-SE.ini`
      - [ ] `src/Greenshot.Plugin.Dropbox/Languages/greenshot.dropbox.tr-TR.ini`
      - [ ] `src/Greenshot.Plugin.Dropbox/Languages/greenshot.dropbox.uk-UA.ini`
      - [ ] `src/Greenshot.Plugin.Dropbox/Languages/greenshot.dropbox.va-VA.ini`
      - [ ] `src/Greenshot.Plugin.Dropbox/Languages/greenshot.dropbox.vi-VN.ini`
      - [ ] `src/Greenshot.Plugin.Dropbox/Languages/greenshot.dropbox.zh-CN.ini`
      - [ ] `src/Greenshot.Plugin.Dropbox/Languages/greenshot.dropbox.zh-TW.ini`
    - 📁 `src/Greenshot.Plugin.Dropbox/Properties/`
      - [ ] `src/Greenshot.Plugin.Dropbox/Properties/AssemblyInfo.cs`
    - 📁 `src/Greenshot.Plugin.Dropbox/Recipes/`
      - [x] `src/Greenshot.Plugin.Dropbox/Recipes/DropboxStep.cs`
    - 📁 `src/Greenshot.Plugin.Dropbox/Views/`
      - [x] `src/Greenshot.Plugin.Dropbox/Views/DropboxConfigurationView.xaml`
      - [x] `src/Greenshot.Plugin.Dropbox/Views/DropboxConfigurationView.xaml.cs`
  - 📁 `src/Greenshot.Plugin.ExternalCommand/`
    - 📁 `src/Greenshot.Plugin.ExternalCommand/Destinations/`
      - [x] `src/Greenshot.Plugin.ExternalCommand/Destinations/ExternalCommandDestination.cs`
    - [x] `src/Greenshot.Plugin.ExternalCommand/ExternalCommandConfigurationImpl.cs`
    - [x] `src/Greenshot.Plugin.ExternalCommand/ExternalCommandPlugin.cs`
    - [x] `src/Greenshot.Plugin.ExternalCommand/Greenshot.Plugin.ExternalCommand.csproj`
    - [x] `src/Greenshot.Plugin.ExternalCommand/IconCache.cs`
    - [x] `src/Greenshot.Plugin.ExternalCommand/IExternalCommandConfiguration.cs`
    - [ ] `src/Greenshot.Plugin.ExternalCommand/IExternalCommandLanguage.cs`
    - 📁 `src/Greenshot.Plugin.ExternalCommand/Languages/`
      - [ ] `src/Greenshot.Plugin.ExternalCommand/Languages/greenshot.externalcommand.ar-SY.ini`
      - [ ] `src/Greenshot.Plugin.ExternalCommand/Languages/greenshot.externalcommand.ca-CA.ini`
      - [ ] `src/Greenshot.Plugin.ExternalCommand/Languages/greenshot.externalcommand.cs-CZ.ini`
      - [ ] `src/Greenshot.Plugin.ExternalCommand/Languages/greenshot.externalcommand.da-DK.ini`
      - [ ] `src/Greenshot.Plugin.ExternalCommand/Languages/greenshot.externalcommand.de-DE.ini`
      - [ ] `src/Greenshot.Plugin.ExternalCommand/Languages/greenshot.externalcommand.de-x-franconia.ini`
      - [ ] `src/Greenshot.Plugin.ExternalCommand/Languages/greenshot.externalcommand.el-GR.ini`
      - [ ] `src/Greenshot.Plugin.ExternalCommand/Languages/greenshot.externalcommand.en-US.ini`
      - [ ] `src/Greenshot.Plugin.ExternalCommand/Languages/greenshot.externalcommand.es-ES.ini`
      - [ ] `src/Greenshot.Plugin.ExternalCommand/Languages/greenshot.externalcommand.et-EE.ini`
      - [ ] `src/Greenshot.Plugin.ExternalCommand/Languages/greenshot.externalcommand.fa-IR.ini`
      - [ ] `src/Greenshot.Plugin.ExternalCommand/Languages/greenshot.externalcommand.fi-FI.ini`
      - [ ] `src/Greenshot.Plugin.ExternalCommand/Languages/greenshot.externalcommand.fr-FR.ini`
      - [ ] `src/Greenshot.Plugin.ExternalCommand/Languages/greenshot.externalcommand.fr-QC.ini`
      - [ ] `src/Greenshot.Plugin.ExternalCommand/Languages/greenshot.externalcommand.he-IL.ini`
      - [ ] `src/Greenshot.Plugin.ExternalCommand/Languages/greenshot.externalcommand.hu-HU.ini`
      - [ ] `src/Greenshot.Plugin.ExternalCommand/Languages/greenshot.externalcommand.id-ID.ini`
      - [ ] `src/Greenshot.Plugin.ExternalCommand/Languages/greenshot.externalcommand.it-IT.ini`
      - [ ] `src/Greenshot.Plugin.ExternalCommand/Languages/greenshot.externalcommand.ja-JP.ini`
      - [ ] `src/Greenshot.Plugin.ExternalCommand/Languages/greenshot.externalcommand.kab-DZ.ini`
      - [ ] `src/Greenshot.Plugin.ExternalCommand/Languages/greenshot.externalcommand.ko-KR.ini`
      - [ ] `src/Greenshot.Plugin.ExternalCommand/Languages/greenshot.externalcommand.lt-LT.ini`
      - [ ] `src/Greenshot.Plugin.ExternalCommand/Languages/greenshot.externalcommand.lv-LV.ini`
      - [ ] `src/Greenshot.Plugin.ExternalCommand/Languages/greenshot.externalcommand.nl-NL.ini`
      - [ ] `src/Greenshot.Plugin.ExternalCommand/Languages/greenshot.externalcommand.nn-NO.ini`
      - [ ] `src/Greenshot.Plugin.ExternalCommand/Languages/greenshot.externalcommand.pl-PL.ini`
      - [ ] `src/Greenshot.Plugin.ExternalCommand/Languages/greenshot.externalcommand.pt-BR.ini`
      - [ ] `src/Greenshot.Plugin.ExternalCommand/Languages/greenshot.externalcommand.pt-PT.ini`
      - [ ] `src/Greenshot.Plugin.ExternalCommand/Languages/greenshot.externalcommand.ro-RO.ini`
      - [ ] `src/Greenshot.Plugin.ExternalCommand/Languages/greenshot.externalcommand.ru-RU.ini`
      - [ ] `src/Greenshot.Plugin.ExternalCommand/Languages/greenshot.externalcommand.sk-SK.ini`
      - [ ] `src/Greenshot.Plugin.ExternalCommand/Languages/greenshot.externalcommand.sl-SI.ini`
      - [ ] `src/Greenshot.Plugin.ExternalCommand/Languages/greenshot.externalcommand.sr-RS.ini`
      - [ ] `src/Greenshot.Plugin.ExternalCommand/Languages/greenshot.externalcommand.sv-SE.ini`
      - [ ] `src/Greenshot.Plugin.ExternalCommand/Languages/greenshot.externalcommand.tr-TR.ini`
      - [ ] `src/Greenshot.Plugin.ExternalCommand/Languages/greenshot.externalcommand.uk-UA.ini`
      - [ ] `src/Greenshot.Plugin.ExternalCommand/Languages/greenshot.externalcommand.va-VA.ini`
      - [ ] `src/Greenshot.Plugin.ExternalCommand/Languages/greenshot.externalcommand.vi-VN.ini`
      - [ ] `src/Greenshot.Plugin.ExternalCommand/Languages/greenshot.externalcommand.zh-CN.ini`
      - [ ] `src/Greenshot.Plugin.ExternalCommand/Languages/greenshot.externalcommand.zh-TW.ini`
    - 📁 `src/Greenshot.Plugin.ExternalCommand/Properties/`
      - [ ] `src/Greenshot.Plugin.ExternalCommand/Properties/AssemblyInfo.cs`
    - 📁 `src/Greenshot.Plugin.ExternalCommand/Recipes/`
      - [x] `src/Greenshot.Plugin.ExternalCommand/Recipes/ExternalCommandStep.cs`
    - 📁 `src/Greenshot.Plugin.ExternalCommand/Running/`
      - [x] `src/Greenshot.Plugin.ExternalCommand/Running/CommandDefinition.cs`
      - [x] `src/Greenshot.Plugin.ExternalCommand/Running/CommandDefinitions.cs`
      - [x] `src/Greenshot.Plugin.ExternalCommand/Running/CommandRunner.cs`
      - [x] `src/Greenshot.Plugin.ExternalCommand/Running/InstalledApps.cs`
    - 📁 `src/Greenshot.Plugin.ExternalCommand/ViewModels/`
      - [x] `src/Greenshot.Plugin.ExternalCommand/ViewModels/AppPickerViewModel.cs`
      - [x] `src/Greenshot.Plugin.ExternalCommand/ViewModels/CommandEditorViewModel.cs`
      - [x] `src/Greenshot.Plugin.ExternalCommand/ViewModels/CommandSettingsViewModel.cs`
    - 📁 `src/Greenshot.Plugin.ExternalCommand/Views/`
      - [x] `src/Greenshot.Plugin.ExternalCommand/Views/AppPickerWindow.xaml`
      - [x] `src/Greenshot.Plugin.ExternalCommand/Views/AppPickerWindow.xaml.cs`
      - [x] `src/Greenshot.Plugin.ExternalCommand/Views/CommandEditorWindow.xaml`
      - [x] `src/Greenshot.Plugin.ExternalCommand/Views/CommandEditorWindow.xaml.cs`
      - [x] `src/Greenshot.Plugin.ExternalCommand/Views/CommandSettingsView.xaml`
      - [x] `src/Greenshot.Plugin.ExternalCommand/Views/CommandSettingsView.xaml.cs`
  - 📁 `src/Greenshot.Plugin.GreenBoard/`
    - [ ] `src/Greenshot.Plugin.GreenBoard/GreenBoardIconProvider.cs`
    - [ ] `src/Greenshot.Plugin.GreenBoard/GreenBoardKeys.cs`
    - [ ] `src/Greenshot.Plugin.GreenBoard/GreenBoardPlugin.cs`
    - [ ] `src/Greenshot.Plugin.GreenBoard/Greenshot.Plugin.GreenBoard.csproj`
    - [ ] `src/Greenshot.Plugin.GreenBoard/IGreenBoardConfiguration.cs`
    - [ ] `src/Greenshot.Plugin.GreenBoard/IGreenBoardLanguage.cs`
    - 📁 `src/Greenshot.Plugin.GreenBoard/Languages/`
      - [ ] `src/Greenshot.Plugin.GreenBoard/Languages/greenshot.greenboard.ar-SY.ini`
      - [ ] `src/Greenshot.Plugin.GreenBoard/Languages/greenshot.greenboard.ca-CA.ini`
      - [ ] `src/Greenshot.Plugin.GreenBoard/Languages/greenshot.greenboard.cs-CZ.ini`
      - [ ] `src/Greenshot.Plugin.GreenBoard/Languages/greenshot.greenboard.da-DK.ini`
      - [ ] `src/Greenshot.Plugin.GreenBoard/Languages/greenshot.greenboard.de-DE.ini`
      - [ ] `src/Greenshot.Plugin.GreenBoard/Languages/greenshot.greenboard.de-x-franconia.ini`
      - [ ] `src/Greenshot.Plugin.GreenBoard/Languages/greenshot.greenboard.el-GR.ini`
      - [ ] `src/Greenshot.Plugin.GreenBoard/Languages/greenshot.greenboard.en-US.ini`
      - [ ] `src/Greenshot.Plugin.GreenBoard/Languages/greenshot.greenboard.es-ES.ini`
      - [ ] `src/Greenshot.Plugin.GreenBoard/Languages/greenshot.greenboard.et-EE.ini`
      - [ ] `src/Greenshot.Plugin.GreenBoard/Languages/greenshot.greenboard.fa-IR.ini`
      - [ ] `src/Greenshot.Plugin.GreenBoard/Languages/greenshot.greenboard.fi-FI.ini`
      - [ ] `src/Greenshot.Plugin.GreenBoard/Languages/greenshot.greenboard.fr-FR.ini`
      - [ ] `src/Greenshot.Plugin.GreenBoard/Languages/greenshot.greenboard.fr-QC.ini`
      - [ ] `src/Greenshot.Plugin.GreenBoard/Languages/greenshot.greenboard.he-IL.ini`
      - [ ] `src/Greenshot.Plugin.GreenBoard/Languages/greenshot.greenboard.hu-HU.ini`
      - [ ] `src/Greenshot.Plugin.GreenBoard/Languages/greenshot.greenboard.id-ID.ini`
      - [ ] `src/Greenshot.Plugin.GreenBoard/Languages/greenshot.greenboard.it-IT.ini`
      - [ ] `src/Greenshot.Plugin.GreenBoard/Languages/greenshot.greenboard.ja-JP.ini`
      - [ ] `src/Greenshot.Plugin.GreenBoard/Languages/greenshot.greenboard.kab-DZ.ini`
      - [ ] `src/Greenshot.Plugin.GreenBoard/Languages/greenshot.greenboard.ko-KR.ini`
      - [ ] `src/Greenshot.Plugin.GreenBoard/Languages/greenshot.greenboard.lt-LT.ini`
      - [ ] `src/Greenshot.Plugin.GreenBoard/Languages/greenshot.greenboard.lv-LV.ini`
      - [ ] `src/Greenshot.Plugin.GreenBoard/Languages/greenshot.greenboard.nl-NL.ini`
      - [ ] `src/Greenshot.Plugin.GreenBoard/Languages/greenshot.greenboard.nn-NO.ini`
      - [ ] `src/Greenshot.Plugin.GreenBoard/Languages/greenshot.greenboard.pl-PL.ini`
      - [ ] `src/Greenshot.Plugin.GreenBoard/Languages/greenshot.greenboard.pt-BR.ini`
      - [ ] `src/Greenshot.Plugin.GreenBoard/Languages/greenshot.greenboard.pt-PT.ini`
      - [ ] `src/Greenshot.Plugin.GreenBoard/Languages/greenshot.greenboard.ro-RO.ini`
      - [ ] `src/Greenshot.Plugin.GreenBoard/Languages/greenshot.greenboard.ru-RU.ini`
      - [ ] `src/Greenshot.Plugin.GreenBoard/Languages/greenshot.greenboard.sk-SK.ini`
      - [ ] `src/Greenshot.Plugin.GreenBoard/Languages/greenshot.greenboard.sl-SI.ini`
      - [ ] `src/Greenshot.Plugin.GreenBoard/Languages/greenshot.greenboard.sr-RS.ini`
      - [ ] `src/Greenshot.Plugin.GreenBoard/Languages/greenshot.greenboard.sv-SE.ini`
      - [ ] `src/Greenshot.Plugin.GreenBoard/Languages/greenshot.greenboard.tr-TR.ini`
      - [ ] `src/Greenshot.Plugin.GreenBoard/Languages/greenshot.greenboard.uk-UA.ini`
      - [ ] `src/Greenshot.Plugin.GreenBoard/Languages/greenshot.greenboard.va-VA.ini`
      - [ ] `src/Greenshot.Plugin.GreenBoard/Languages/greenshot.greenboard.vi-VN.ini`
      - [ ] `src/Greenshot.Plugin.GreenBoard/Languages/greenshot.greenboard.zh-CN.ini`
      - [ ] `src/Greenshot.Plugin.GreenBoard/Languages/greenshot.greenboard.zh-TW.ini`
    - 📁 `src/Greenshot.Plugin.GreenBoard/Properties/`
      - [ ] `src/Greenshot.Plugin.GreenBoard/Properties/AssemblyInfo.cs`
    - 📁 `src/Greenshot.Plugin.GreenBoard/Recipes/`
      - [ ] `src/Greenshot.Plugin.GreenBoard/Recipes/GreenBoardRecipes.cs`
      - [ ] `src/Greenshot.Plugin.GreenBoard/Recipes/GreenBoardStep.cs`
    - 📁 `src/Greenshot.Plugin.GreenBoard/Views/`
      - [ ] `src/Greenshot.Plugin.GreenBoard/Views/ClockWidget.cs`
      - [ ] `src/Greenshot.Plugin.GreenBoard/Views/ElementSnapper.cs`
      - [ ] `src/Greenshot.Plugin.GreenBoard/Views/GreenBoardSettingsView.cs`
      - [ ] `src/Greenshot.Plugin.GreenBoard/Views/GreenBoardWindow.cs`
      - [ ] `src/Greenshot.Plugin.GreenBoard/Views/LiveMagnifier.cs`
      - [ ] `src/Greenshot.Plugin.GreenBoard/Views/SystemCursor.cs`
  - 📁 `src/Greenshot.Plugin.Office/`
    - 📁 `src/Greenshot.Plugin.Office/Destinations/`
      - [ ] `src/Greenshot.Plugin.Office/Destinations/ExcelDestination.cs`
      - [ ] `src/Greenshot.Plugin.Office/Destinations/OfficeDestinationBase.cs`
      - [ ] `src/Greenshot.Plugin.Office/Destinations/OneNoteDestination.cs`
      - [x] `src/Greenshot.Plugin.Office/Destinations/OutlookDestination.cs`
      - [ ] `src/Greenshot.Plugin.Office/Destinations/PowerpointDestination.cs`
      - [ ] `src/Greenshot.Plugin.Office/Destinations/WordDestination.cs`
    - [ ] `src/Greenshot.Plugin.Office/Greenshot.Plugin.Office.csproj`
    - [ ] `src/Greenshot.Plugin.Office/IOfficeConfiguration.cs`
    - [ ] `src/Greenshot.Plugin.Office/IOfficeLanguage.cs`
    - 📁 `src/Greenshot.Plugin.Office/Languages/`
      - [ ] `src/Greenshot.Plugin.Office/Languages/greenshot.office.ar-SY.ini`
      - [ ] `src/Greenshot.Plugin.Office/Languages/greenshot.office.ca-CA.ini`
      - [ ] `src/Greenshot.Plugin.Office/Languages/greenshot.office.cs-CZ.ini`
      - [ ] `src/Greenshot.Plugin.Office/Languages/greenshot.office.da-DK.ini`
      - [ ] `src/Greenshot.Plugin.Office/Languages/greenshot.office.de-DE.ini`
      - [ ] `src/Greenshot.Plugin.Office/Languages/greenshot.office.de-x-franconia.ini`
      - [ ] `src/Greenshot.Plugin.Office/Languages/greenshot.office.el-GR.ini`
      - [ ] `src/Greenshot.Plugin.Office/Languages/greenshot.office.en-US.ini`
      - [ ] `src/Greenshot.Plugin.Office/Languages/greenshot.office.es-ES.ini`
      - [ ] `src/Greenshot.Plugin.Office/Languages/greenshot.office.et-EE.ini`
      - [ ] `src/Greenshot.Plugin.Office/Languages/greenshot.office.fa-IR.ini`
      - [ ] `src/Greenshot.Plugin.Office/Languages/greenshot.office.fi-FI.ini`
      - [ ] `src/Greenshot.Plugin.Office/Languages/greenshot.office.fr-FR.ini`
      - [ ] `src/Greenshot.Plugin.Office/Languages/greenshot.office.fr-QC.ini`
      - [ ] `src/Greenshot.Plugin.Office/Languages/greenshot.office.he-IL.ini`
      - [ ] `src/Greenshot.Plugin.Office/Languages/greenshot.office.hu-HU.ini`
      - [ ] `src/Greenshot.Plugin.Office/Languages/greenshot.office.id-ID.ini`
      - [ ] `src/Greenshot.Plugin.Office/Languages/greenshot.office.it-IT.ini`
      - [ ] `src/Greenshot.Plugin.Office/Languages/greenshot.office.ja-JP.ini`
      - [ ] `src/Greenshot.Plugin.Office/Languages/greenshot.office.kab-DZ.ini`
      - [ ] `src/Greenshot.Plugin.Office/Languages/greenshot.office.ko-KR.ini`
      - [ ] `src/Greenshot.Plugin.Office/Languages/greenshot.office.lt-LT.ini`
      - [ ] `src/Greenshot.Plugin.Office/Languages/greenshot.office.lv-LV.ini`
      - [ ] `src/Greenshot.Plugin.Office/Languages/greenshot.office.nl-NL.ini`
      - [ ] `src/Greenshot.Plugin.Office/Languages/greenshot.office.nn-NO.ini`
      - [ ] `src/Greenshot.Plugin.Office/Languages/greenshot.office.pl-PL.ini`
      - [ ] `src/Greenshot.Plugin.Office/Languages/greenshot.office.pt-BR.ini`
      - [ ] `src/Greenshot.Plugin.Office/Languages/greenshot.office.pt-PT.ini`
      - [ ] `src/Greenshot.Plugin.Office/Languages/greenshot.office.ro-RO.ini`
      - [ ] `src/Greenshot.Plugin.Office/Languages/greenshot.office.ru-RU.ini`
      - [ ] `src/Greenshot.Plugin.Office/Languages/greenshot.office.sk-SK.ini`
      - [ ] `src/Greenshot.Plugin.Office/Languages/greenshot.office.sl-SI.ini`
      - [ ] `src/Greenshot.Plugin.Office/Languages/greenshot.office.sr-RS.ini`
      - [ ] `src/Greenshot.Plugin.Office/Languages/greenshot.office.sv-SE.ini`
      - [ ] `src/Greenshot.Plugin.Office/Languages/greenshot.office.tr-TR.ini`
      - [ ] `src/Greenshot.Plugin.Office/Languages/greenshot.office.uk-UA.ini`
      - [ ] `src/Greenshot.Plugin.Office/Languages/greenshot.office.va-VA.ini`
      - [ ] `src/Greenshot.Plugin.Office/Languages/greenshot.office.vi-VN.ini`
      - [ ] `src/Greenshot.Plugin.Office/Languages/greenshot.office.zh-CN.ini`
      - [ ] `src/Greenshot.Plugin.Office/Languages/greenshot.office.zh-TW.ini`
    - 📁 `src/Greenshot.Plugin.Office/OfficeExport/`
      - 📁 `src/Greenshot.Plugin.Office/OfficeExport/Entities/`
        - [ ] `src/Greenshot.Plugin.Office/OfficeExport/Entities/OneNoteNotebook.cs`
        - [ ] `src/Greenshot.Plugin.Office/OfficeExport/Entities/OneNotePage.cs`
        - [ ] `src/Greenshot.Plugin.Office/OfficeExport/Entities/OneNoteSection.cs`
      - [ ] `src/Greenshot.Plugin.Office/OfficeExport/ExcelExporter.cs`
      - [ ] `src/Greenshot.Plugin.Office/OfficeExport/OneNoteExporter.cs`
      - [x] `src/Greenshot.Plugin.Office/OfficeExport/OutlookEmailExporter.cs`
      - [ ] `src/Greenshot.Plugin.Office/OfficeExport/PowerpointExporter.cs`
      - [ ] `src/Greenshot.Plugin.Office/OfficeExport/WordExporter.cs`
    - 📁 `src/Greenshot.Plugin.Office/OfficeInterop/`
      - [ ] `src/Greenshot.Plugin.Office/OfficeInterop/EmailFormat.cs`
      - [ ] `src/Greenshot.Plugin.Office/OfficeInterop/Excel.cs`
      - [ ] `src/Greenshot.Plugin.Office/OfficeInterop/OfficeApplication.cs`
      - [ ] `src/Greenshot.Plugin.Office/OfficeInterop/OneNote.cs`
      - [ ] `src/Greenshot.Plugin.Office/OfficeInterop/Outlook.cs`
      - [ ] `src/Greenshot.Plugin.Office/OfficeInterop/PowerPoint.cs`
      - [ ] `src/Greenshot.Plugin.Office/OfficeInterop/Word.cs`
    - [ ] `src/Greenshot.Plugin.Office/OfficePlugin.cs`
    - 📁 `src/Greenshot.Plugin.Office/Properties/`
      - [ ] `src/Greenshot.Plugin.Office/Properties/AssemblyInfo.cs`
    - 📁 `src/Greenshot.Plugin.Office/Recipes/`
      - [ ] `src/Greenshot.Plugin.Office/Recipes/OfficeStep.cs`
    - 📁 `src/Greenshot.Plugin.Office/Views/`
      - [ ] `src/Greenshot.Plugin.Office/Views/OfficeConfigurationView.xaml`
      - [ ] `src/Greenshot.Plugin.Office/Views/OfficeConfigurationView.xaml.cs`
  - 📁 `src/Greenshot.Plugin.Pdf/`
    - 📁 `src/Greenshot.Plugin.Pdf/Configuration/`
      - [ ] `src/Greenshot.Plugin.Pdf/Configuration/IPdfConfiguration.cs`
      - [ ] `src/Greenshot.Plugin.Pdf/Configuration/PdfMeasurementUnits.cs`
      - [ ] `src/Greenshot.Plugin.Pdf/Configuration/PdfPageSizes.cs`
      - [ ] `src/Greenshot.Plugin.Pdf/Configuration/PdfScalingModes.cs`
    - 📁 `src/Greenshot.Plugin.Pdf/Destinations/`
      - [ ] `src/Greenshot.Plugin.Pdf/Destinations/PdfDestination.cs`
    - 📁 `src/Greenshot.Plugin.Pdf/FileFormatHandlers/`
      - [ ] `src/Greenshot.Plugin.Pdf/FileFormatHandlers/PdfFileFormatHandler.cs`
    - [ ] `src/Greenshot.Plugin.Pdf/Greenshot.Plugin.Pdf.csproj`
    - [ ] `src/Greenshot.Plugin.Pdf/IPdfLanguage.cs`
    - 📁 `src/Greenshot.Plugin.Pdf/Languages/`
      - [ ] `src/Greenshot.Plugin.Pdf/Languages/greenshot.pdf.ar-SY.ini`
      - [ ] `src/Greenshot.Plugin.Pdf/Languages/greenshot.pdf.ca-CA.ini`
      - [ ] `src/Greenshot.Plugin.Pdf/Languages/greenshot.pdf.cs-CZ.ini`
      - [ ] `src/Greenshot.Plugin.Pdf/Languages/greenshot.pdf.da-DK.ini`
      - [ ] `src/Greenshot.Plugin.Pdf/Languages/greenshot.pdf.de-DE.ini`
      - [ ] `src/Greenshot.Plugin.Pdf/Languages/greenshot.pdf.de-x-franconia.ini`
      - [ ] `src/Greenshot.Plugin.Pdf/Languages/greenshot.pdf.el-GR.ini`
      - [ ] `src/Greenshot.Plugin.Pdf/Languages/greenshot.pdf.en-US.ini`
      - [ ] `src/Greenshot.Plugin.Pdf/Languages/greenshot.pdf.es-ES.ini`
      - [ ] `src/Greenshot.Plugin.Pdf/Languages/greenshot.pdf.et-EE.ini`
      - [ ] `src/Greenshot.Plugin.Pdf/Languages/greenshot.pdf.fa-IR.ini`
      - [ ] `src/Greenshot.Plugin.Pdf/Languages/greenshot.pdf.fi-FI.ini`
      - [ ] `src/Greenshot.Plugin.Pdf/Languages/greenshot.pdf.fr-FR.ini`
      - [ ] `src/Greenshot.Plugin.Pdf/Languages/greenshot.pdf.fr-QC.ini`
      - [ ] `src/Greenshot.Plugin.Pdf/Languages/greenshot.pdf.he-IL.ini`
      - [ ] `src/Greenshot.Plugin.Pdf/Languages/greenshot.pdf.hu-HU.ini`
      - [ ] `src/Greenshot.Plugin.Pdf/Languages/greenshot.pdf.id-ID.ini`
      - [ ] `src/Greenshot.Plugin.Pdf/Languages/greenshot.pdf.it-IT.ini`
      - [ ] `src/Greenshot.Plugin.Pdf/Languages/greenshot.pdf.ja-JP.ini`
      - [ ] `src/Greenshot.Plugin.Pdf/Languages/greenshot.pdf.kab-DZ.ini`
      - [ ] `src/Greenshot.Plugin.Pdf/Languages/greenshot.pdf.ko-KR.ini`
      - [ ] `src/Greenshot.Plugin.Pdf/Languages/greenshot.pdf.lt-LT.ini`
      - [ ] `src/Greenshot.Plugin.Pdf/Languages/greenshot.pdf.lv-LV.ini`
      - [ ] `src/Greenshot.Plugin.Pdf/Languages/greenshot.pdf.nl-NL.ini`
      - [ ] `src/Greenshot.Plugin.Pdf/Languages/greenshot.pdf.nn-NO.ini`
      - [ ] `src/Greenshot.Plugin.Pdf/Languages/greenshot.pdf.pl-PL.ini`
      - [ ] `src/Greenshot.Plugin.Pdf/Languages/greenshot.pdf.pt-BR.ini`
      - [ ] `src/Greenshot.Plugin.Pdf/Languages/greenshot.pdf.pt-PT.ini`
      - [ ] `src/Greenshot.Plugin.Pdf/Languages/greenshot.pdf.ro-RO.ini`
      - [ ] `src/Greenshot.Plugin.Pdf/Languages/greenshot.pdf.ru-RU.ini`
      - [ ] `src/Greenshot.Plugin.Pdf/Languages/greenshot.pdf.sk-SK.ini`
      - [ ] `src/Greenshot.Plugin.Pdf/Languages/greenshot.pdf.sl-SI.ini`
      - [ ] `src/Greenshot.Plugin.Pdf/Languages/greenshot.pdf.sr-RS.ini`
      - [ ] `src/Greenshot.Plugin.Pdf/Languages/greenshot.pdf.sv-SE.ini`
      - [ ] `src/Greenshot.Plugin.Pdf/Languages/greenshot.pdf.tr-TR.ini`
      - [ ] `src/Greenshot.Plugin.Pdf/Languages/greenshot.pdf.uk-UA.ini`
      - [ ] `src/Greenshot.Plugin.Pdf/Languages/greenshot.pdf.va-VA.ini`
      - [ ] `src/Greenshot.Plugin.Pdf/Languages/greenshot.pdf.vi-VN.ini`
      - [ ] `src/Greenshot.Plugin.Pdf/Languages/greenshot.pdf.zh-CN.ini`
      - [ ] `src/Greenshot.Plugin.Pdf/Languages/greenshot.pdf.zh-TW.ini`
    - [ ] `src/Greenshot.Plugin.Pdf/PdfDocumentWriter.cs`
    - [ ] `src/Greenshot.Plugin.Pdf/PdfPlugin.cs`
    - 📁 `src/Greenshot.Plugin.Pdf/Properties/`
      - [ ] `src/Greenshot.Plugin.Pdf/Properties/AssemblyInfo.cs`
    - 📁 `src/Greenshot.Plugin.Pdf/Recipes/`
      - [ ] `src/Greenshot.Plugin.Pdf/Recipes/PdfStep.cs`
    - 📁 `src/Greenshot.Plugin.Pdf/ViewModels/`
      - [ ] `src/Greenshot.Plugin.Pdf/ViewModels/PdfConfigurationViewModel.cs`
    - 📁 `src/Greenshot.Plugin.Pdf/Views/`
      - [ ] `src/Greenshot.Plugin.Pdf/Views/PdfConfigurationControl.xaml`
      - [ ] `src/Greenshot.Plugin.Pdf/Views/PdfConfigurationControl.xaml.cs`
  - 📁 `src/Greenshot.Plugin.RapidOcr/`
    - 📁 `src/Greenshot.Plugin.RapidOcr/Files/`
      - [x] `src/Greenshot.Plugin.RapidOcr/Files/RapidOcrFiles.cs`
      - [x] `src/Greenshot.Plugin.RapidOcr/Files/RemoteZip.cs`
    - [ ] `src/Greenshot.Plugin.RapidOcr/Greenshot.Plugin.RapidOcr.csproj`
    - [x] `src/Greenshot.Plugin.RapidOcr/IRapidOcrConfiguration.cs`
    - [ ] `src/Greenshot.Plugin.RapidOcr/IRapidOcrLanguage.cs`
    - 📁 `src/Greenshot.Plugin.RapidOcr/Languages/`
      - [ ] `src/Greenshot.Plugin.RapidOcr/Languages/greenshot.rapidocr.ar-SY.ini`
      - [ ] `src/Greenshot.Plugin.RapidOcr/Languages/greenshot.rapidocr.ca-CA.ini`
      - [ ] `src/Greenshot.Plugin.RapidOcr/Languages/greenshot.rapidocr.cs-CZ.ini`
      - [ ] `src/Greenshot.Plugin.RapidOcr/Languages/greenshot.rapidocr.da-DK.ini`
      - [ ] `src/Greenshot.Plugin.RapidOcr/Languages/greenshot.rapidocr.de-DE.ini`
      - [ ] `src/Greenshot.Plugin.RapidOcr/Languages/greenshot.rapidocr.de-x-franconia.ini`
      - [ ] `src/Greenshot.Plugin.RapidOcr/Languages/greenshot.rapidocr.el-GR.ini`
      - [ ] `src/Greenshot.Plugin.RapidOcr/Languages/greenshot.rapidocr.en-US.ini`
      - [ ] `src/Greenshot.Plugin.RapidOcr/Languages/greenshot.rapidocr.es-ES.ini`
      - [ ] `src/Greenshot.Plugin.RapidOcr/Languages/greenshot.rapidocr.et-EE.ini`
      - [ ] `src/Greenshot.Plugin.RapidOcr/Languages/greenshot.rapidocr.fa-IR.ini`
      - [ ] `src/Greenshot.Plugin.RapidOcr/Languages/greenshot.rapidocr.fi-FI.ini`
      - [ ] `src/Greenshot.Plugin.RapidOcr/Languages/greenshot.rapidocr.fr-FR.ini`
      - [ ] `src/Greenshot.Plugin.RapidOcr/Languages/greenshot.rapidocr.fr-QC.ini`
      - [ ] `src/Greenshot.Plugin.RapidOcr/Languages/greenshot.rapidocr.he-IL.ini`
      - [ ] `src/Greenshot.Plugin.RapidOcr/Languages/greenshot.rapidocr.hu-HU.ini`
      - [ ] `src/Greenshot.Plugin.RapidOcr/Languages/greenshot.rapidocr.id-ID.ini`
      - [ ] `src/Greenshot.Plugin.RapidOcr/Languages/greenshot.rapidocr.it-IT.ini`
      - [ ] `src/Greenshot.Plugin.RapidOcr/Languages/greenshot.rapidocr.ja-JP.ini`
      - [ ] `src/Greenshot.Plugin.RapidOcr/Languages/greenshot.rapidocr.kab-DZ.ini`
      - [ ] `src/Greenshot.Plugin.RapidOcr/Languages/greenshot.rapidocr.ko-KR.ini`
      - [ ] `src/Greenshot.Plugin.RapidOcr/Languages/greenshot.rapidocr.lt-LT.ini`
      - [ ] `src/Greenshot.Plugin.RapidOcr/Languages/greenshot.rapidocr.lv-LV.ini`
      - [ ] `src/Greenshot.Plugin.RapidOcr/Languages/greenshot.rapidocr.nl-NL.ini`
      - [ ] `src/Greenshot.Plugin.RapidOcr/Languages/greenshot.rapidocr.nn-NO.ini`
      - [ ] `src/Greenshot.Plugin.RapidOcr/Languages/greenshot.rapidocr.pl-PL.ini`
      - [ ] `src/Greenshot.Plugin.RapidOcr/Languages/greenshot.rapidocr.pt-BR.ini`
      - [ ] `src/Greenshot.Plugin.RapidOcr/Languages/greenshot.rapidocr.pt-PT.ini`
      - [ ] `src/Greenshot.Plugin.RapidOcr/Languages/greenshot.rapidocr.ro-RO.ini`
      - [ ] `src/Greenshot.Plugin.RapidOcr/Languages/greenshot.rapidocr.ru-RU.ini`
      - [ ] `src/Greenshot.Plugin.RapidOcr/Languages/greenshot.rapidocr.sk-SK.ini`
      - [ ] `src/Greenshot.Plugin.RapidOcr/Languages/greenshot.rapidocr.sl-SI.ini`
      - [ ] `src/Greenshot.Plugin.RapidOcr/Languages/greenshot.rapidocr.sr-RS.ini`
      - [ ] `src/Greenshot.Plugin.RapidOcr/Languages/greenshot.rapidocr.sv-SE.ini`
      - [ ] `src/Greenshot.Plugin.RapidOcr/Languages/greenshot.rapidocr.tr-TR.ini`
      - [ ] `src/Greenshot.Plugin.RapidOcr/Languages/greenshot.rapidocr.uk-UA.ini`
      - [ ] `src/Greenshot.Plugin.RapidOcr/Languages/greenshot.rapidocr.va-VA.ini`
      - [ ] `src/Greenshot.Plugin.RapidOcr/Languages/greenshot.rapidocr.vi-VN.ini`
      - [ ] `src/Greenshot.Plugin.RapidOcr/Languages/greenshot.rapidocr.zh-CN.ini`
      - [ ] `src/Greenshot.Plugin.RapidOcr/Languages/greenshot.rapidocr.zh-TW.ini`
    - 📁 `src/Greenshot.Plugin.RapidOcr/Licenses/`
      - [ ] `src/Greenshot.Plugin.RapidOcr/Licenses/NOTICE.txt`
      - [ ] `src/Greenshot.Plugin.RapidOcr/Licenses/onnxruntime-LICENSE.txt`
      - [ ] `src/Greenshot.Plugin.RapidOcr/Licenses/RapidOCR-LICENSE.txt`
      - [ ] `src/Greenshot.Plugin.RapidOcr/Licenses/RapidOCR-MODEL_LICENSES.md`
    - 📁 `src/Greenshot.Plugin.RapidOcr/Properties/`
      - [ ] `src/Greenshot.Plugin.RapidOcr/Properties/AssemblyInfo.cs`
    - [x] `src/Greenshot.Plugin.RapidOcr/RapidOcrEngine.cs`
    - [x] `src/Greenshot.Plugin.RapidOcr/RapidOcrPlugin.cs`
    - 📁 `src/Greenshot.Plugin.RapidOcr/Recognition/`
      - [ ] `src/Greenshot.Plugin.RapidOcr/Recognition/BgrImage.cs`
      - [ ] `src/Greenshot.Plugin.RapidOcr/Recognition/NativeBuffer.cs`
      - [ ] `src/Greenshot.Plugin.RapidOcr/Recognition/RapidOcrPipeline.cs`
      - [ ] `src/Greenshot.Plugin.RapidOcr/Recognition/TextBoxFinder.cs`
      - [ ] `src/Greenshot.Plugin.RapidOcr/Recognition/TextModels.cs`
    - 📁 `src/Greenshot.Plugin.RapidOcr/ViewModels/`
      - [x] `src/Greenshot.Plugin.RapidOcr/ViewModels/RapidOcrDownloadViewModel.cs`
    - 📁 `src/Greenshot.Plugin.RapidOcr/Views/`
      - [ ] `src/Greenshot.Plugin.RapidOcr/Views/RapidOcrConfigurationView.xaml`
      - [x] `src/Greenshot.Plugin.RapidOcr/Views/RapidOcrConfigurationView.xaml.cs`
      - [x] `src/Greenshot.Plugin.RapidOcr/Views/RapidOcrDownloadWindow.xaml`
      - [x] `src/Greenshot.Plugin.RapidOcr/Views/RapidOcrDownloadWindow.xaml.cs`
  - 📁 `src/Greenshot.Plugin.RecipeEditor/`
    - 📁 `src/Greenshot.Plugin.RecipeEditor/Converters/`
      - [ ] `src/Greenshot.Plugin.RecipeEditor/Converters/RecipeEditorConverters.cs`
    - [ ] `src/Greenshot.Plugin.RecipeEditor/Greenshot.Plugin.RecipeEditor.csproj`
    - 📁 `src/Greenshot.Plugin.RecipeEditor/Helpers/`
      - [ ] `src/Greenshot.Plugin.RecipeEditor/Helpers/EditorAnnotationImporter.cs`
    - [ ] `src/Greenshot.Plugin.RecipeEditor/IRecipeEditorLanguage.cs`
    - 📁 `src/Greenshot.Plugin.RecipeEditor/Languages/`
      - [ ] `src/Greenshot.Plugin.RecipeEditor/Languages/greenshot.recipeeditor.ar-SY.ini`
      - [ ] `src/Greenshot.Plugin.RecipeEditor/Languages/greenshot.recipeeditor.ca-CA.ini`
      - [ ] `src/Greenshot.Plugin.RecipeEditor/Languages/greenshot.recipeeditor.cs-CZ.ini`
      - [ ] `src/Greenshot.Plugin.RecipeEditor/Languages/greenshot.recipeeditor.da-DK.ini`
      - [ ] `src/Greenshot.Plugin.RecipeEditor/Languages/greenshot.recipeeditor.de-DE.ini`
      - [ ] `src/Greenshot.Plugin.RecipeEditor/Languages/greenshot.recipeeditor.de-x-franconia.ini`
      - [ ] `src/Greenshot.Plugin.RecipeEditor/Languages/greenshot.recipeeditor.el-GR.ini`
      - [ ] `src/Greenshot.Plugin.RecipeEditor/Languages/greenshot.recipeeditor.en-US.ini`
      - [ ] `src/Greenshot.Plugin.RecipeEditor/Languages/greenshot.recipeeditor.es-ES.ini`
      - [ ] `src/Greenshot.Plugin.RecipeEditor/Languages/greenshot.recipeeditor.et-EE.ini`
      - [ ] `src/Greenshot.Plugin.RecipeEditor/Languages/greenshot.recipeeditor.fa-IR.ini`
      - [ ] `src/Greenshot.Plugin.RecipeEditor/Languages/greenshot.recipeeditor.fi-FI.ini`
      - [ ] `src/Greenshot.Plugin.RecipeEditor/Languages/greenshot.recipeeditor.fr-FR.ini`
      - [ ] `src/Greenshot.Plugin.RecipeEditor/Languages/greenshot.recipeeditor.fr-QC.ini`
      - [ ] `src/Greenshot.Plugin.RecipeEditor/Languages/greenshot.recipeeditor.he-IL.ini`
      - [ ] `src/Greenshot.Plugin.RecipeEditor/Languages/greenshot.recipeeditor.hu-HU.ini`
      - [ ] `src/Greenshot.Plugin.RecipeEditor/Languages/greenshot.recipeeditor.id-ID.ini`
      - [ ] `src/Greenshot.Plugin.RecipeEditor/Languages/greenshot.recipeeditor.it-IT.ini`
      - [ ] `src/Greenshot.Plugin.RecipeEditor/Languages/greenshot.recipeeditor.ja-JP.ini`
      - [ ] `src/Greenshot.Plugin.RecipeEditor/Languages/greenshot.recipeeditor.kab-DZ.ini`
      - [ ] `src/Greenshot.Plugin.RecipeEditor/Languages/greenshot.recipeeditor.ko-KR.ini`
      - [ ] `src/Greenshot.Plugin.RecipeEditor/Languages/greenshot.recipeeditor.lt-LT.ini`
      - [ ] `src/Greenshot.Plugin.RecipeEditor/Languages/greenshot.recipeeditor.lv-LV.ini`
      - [ ] `src/Greenshot.Plugin.RecipeEditor/Languages/greenshot.recipeeditor.nl-NL.ini`
      - [ ] `src/Greenshot.Plugin.RecipeEditor/Languages/greenshot.recipeeditor.nn-NO.ini`
      - [ ] `src/Greenshot.Plugin.RecipeEditor/Languages/greenshot.recipeeditor.pl-PL.ini`
      - [ ] `src/Greenshot.Plugin.RecipeEditor/Languages/greenshot.recipeeditor.pt-BR.ini`
      - [ ] `src/Greenshot.Plugin.RecipeEditor/Languages/greenshot.recipeeditor.pt-PT.ini`
      - [ ] `src/Greenshot.Plugin.RecipeEditor/Languages/greenshot.recipeeditor.ro-RO.ini`
      - [ ] `src/Greenshot.Plugin.RecipeEditor/Languages/greenshot.recipeeditor.ru-RU.ini`
      - [ ] `src/Greenshot.Plugin.RecipeEditor/Languages/greenshot.recipeeditor.sk-SK.ini`
      - [ ] `src/Greenshot.Plugin.RecipeEditor/Languages/greenshot.recipeeditor.sl-SI.ini`
      - [ ] `src/Greenshot.Plugin.RecipeEditor/Languages/greenshot.recipeeditor.sr-RS.ini`
      - [ ] `src/Greenshot.Plugin.RecipeEditor/Languages/greenshot.recipeeditor.sv-SE.ini`
      - [ ] `src/Greenshot.Plugin.RecipeEditor/Languages/greenshot.recipeeditor.tr-TR.ini`
      - [ ] `src/Greenshot.Plugin.RecipeEditor/Languages/greenshot.recipeeditor.uk-UA.ini`
      - [ ] `src/Greenshot.Plugin.RecipeEditor/Languages/greenshot.recipeeditor.va-VA.ini`
      - [ ] `src/Greenshot.Plugin.RecipeEditor/Languages/greenshot.recipeeditor.vi-VN.ini`
      - [ ] `src/Greenshot.Plugin.RecipeEditor/Languages/greenshot.recipeeditor.zh-CN.ini`
      - [ ] `src/Greenshot.Plugin.RecipeEditor/Languages/greenshot.recipeeditor.zh-TW.ini`
    - 📁 `src/Greenshot.Plugin.RecipeEditor/Layout/`
      - [ ] `src/Greenshot.Plugin.RecipeEditor/Layout/DagAutoLayout.cs`
    - [ ] `src/Greenshot.Plugin.RecipeEditor/RecipeEditorPlugin.cs`
    - 📁 `src/Greenshot.Plugin.RecipeEditor/ViewModels/`
      - [ ] `src/Greenshot.Plugin.RecipeEditor/ViewModels/ErrorTransitionItemViewModel.cs`
      - [ ] `src/Greenshot.Plugin.RecipeEditor/ViewModels/NewRecipeChoice.cs`
      - [ ] `src/Greenshot.Plugin.RecipeEditor/ViewModels/RecipeEditorViewModel.cs`
      - [ ] `src/Greenshot.Plugin.RecipeEditor/ViewModels/RecipeEditorViewModel.Extensions.cs`
      - [ ] `src/Greenshot.Plugin.RecipeEditor/ViewModels/RecipeEditorViewModel.Insert.cs`
      - [ ] `src/Greenshot.Plugin.RecipeEditor/ViewModels/RecipeEditorViewModel.Options.cs`
      - [ ] `src/Greenshot.Plugin.RecipeEditor/ViewModels/RecipeEditorViewModel.Translations.cs`
      - [ ] `src/Greenshot.Plugin.RecipeEditor/ViewModels/RecipeManagerViewModel.cs`
      - [ ] `src/Greenshot.Plugin.RecipeEditor/ViewModels/StepConnectionViewModel.cs`
      - [ ] `src/Greenshot.Plugin.RecipeEditor/ViewModels/StepNodeViewModel.cs`
      - [ ] `src/Greenshot.Plugin.RecipeEditor/ViewModels/TestRun.cs`
      - [ ] `src/Greenshot.Plugin.RecipeEditor/ViewModels/TriggerItemViewModel.cs`
      - [ ] `src/Greenshot.Plugin.RecipeEditor/ViewModels/ViewModelBase.cs`
    - 📁 `src/Greenshot.Plugin.RecipeEditor/Views/`
      - [ ] `src/Greenshot.Plugin.RecipeEditor/Views/ImportAnnotationsWindow.xaml`
      - [ ] `src/Greenshot.Plugin.RecipeEditor/Views/ImportAnnotationsWindow.xaml.cs`
      - [ ] `src/Greenshot.Plugin.RecipeEditor/Views/NewRecipeWindow.xaml`
      - [ ] `src/Greenshot.Plugin.RecipeEditor/Views/NewRecipeWindow.xaml.cs`
      - [ ] `src/Greenshot.Plugin.RecipeEditor/Views/RecipeEditorConfigurationView.xaml`
      - [ ] `src/Greenshot.Plugin.RecipeEditor/Views/RecipeEditorConfigurationView.xaml.cs`
      - [ ] `src/Greenshot.Plugin.RecipeEditor/Views/RecipeEditorWindow.xaml`
      - [ ] `src/Greenshot.Plugin.RecipeEditor/Views/RecipeEditorWindow.xaml.cs`
      - [ ] `src/Greenshot.Plugin.RecipeEditor/Views/RecipeManagerWindow.xaml`
      - [ ] `src/Greenshot.Plugin.RecipeEditor/Views/RecipeManagerWindow.xaml.cs`
      - [ ] `src/Greenshot.Plugin.RecipeEditor/Views/SelectEditorWindow.xaml`
      - [ ] `src/Greenshot.Plugin.RecipeEditor/Views/SelectEditorWindow.xaml.cs`
  - 📁 `src/Greenshot.Plugin.Stamps/`
    - [ ] `src/Greenshot.Plugin.Stamps/Greenshot.Plugin.Stamps.csproj`
    - [ ] `src/Greenshot.Plugin.Stamps/IStampsConfiguration.cs`
    - [ ] `src/Greenshot.Plugin.Stamps/IStampsLanguage.cs`
    - 📁 `src/Greenshot.Plugin.Stamps/Languages/`
      - [ ] `src/Greenshot.Plugin.Stamps/Languages/greenshot.stamps.en-US.ini`
    - 📁 `src/Greenshot.Plugin.Stamps/Library/`
      - [ ] `src/Greenshot.Plugin.Stamps/Library/DroppedImages.cs`
      - [ ] `src/Greenshot.Plugin.Stamps/Library/Stamp.cs`
      - [ ] `src/Greenshot.Plugin.Stamps/Library/StampImages.cs`
      - [ ] `src/Greenshot.Plugin.Stamps/Library/StampLibrary.cs`
      - [ ] `src/Greenshot.Plugin.Stamps/Library/StampProvider.cs`
    - 📁 `src/Greenshot.Plugin.Stamps/Properties/`
      - [ ] `src/Greenshot.Plugin.Stamps/Properties/AssemblyInfo.cs`
    - [ ] `src/Greenshot.Plugin.Stamps/StampsPanel.cs`
    - [ ] `src/Greenshot.Plugin.Stamps/StampsPlugin.cs`
    - 📁 `src/Greenshot.Plugin.Stamps/ViewModels/`
      - [ ] `src/Greenshot.Plugin.Stamps/ViewModels/StampsViewModel.cs`
      - [ ] `src/Greenshot.Plugin.Stamps/ViewModels/StampViewModel.cs`
      - [ ] `src/Greenshot.Plugin.Stamps/ViewModels/TagViewModel.cs`
    - 📁 `src/Greenshot.Plugin.Stamps/Views/`
      - [ ] `src/Greenshot.Plugin.Stamps/Views/StampsView.xaml`
      - [ ] `src/Greenshot.Plugin.Stamps/Views/StampsView.xaml.cs`
      - [ ] `src/Greenshot.Plugin.Stamps/Views/StampsWindow.cs`
  - 📁 `src/Greenshot.Plugin.Zxing/`
    - [ ] `src/Greenshot.Plugin.Zxing/BarcodePanel.cs`
    - [ ] `src/Greenshot.Plugin.Zxing/BarcodeSection.cs`
    - 📁 `src/Greenshot.Plugin.Zxing/Destinations/`
      - [ ] `src/Greenshot.Plugin.Zxing/Destinations/ZxingQrDestination.cs`
    - 📁 `src/Greenshot.Plugin.Zxing/Drawing/`
      - [ ] `src/Greenshot.Plugin.Zxing/Drawing/BarcodeChangeMemento.cs`
      - [ ] `src/Greenshot.Plugin.Zxing/Drawing/BarcodeContainer.cs`
      - [ ] `src/Greenshot.Plugin.Zxing/Drawing/ZxingModel.cs`
    - [ ] `src/Greenshot.Plugin.Zxing/Greenshot.Plugin.Zxing.csproj`
    - [ ] `src/Greenshot.Plugin.Zxing/IZxingConfiguration.cs`
    - [ ] `src/Greenshot.Plugin.Zxing/IZxingLanguage.cs`
    - 📁 `src/Greenshot.Plugin.Zxing/Languages/`
      - [ ] `src/Greenshot.Plugin.Zxing/Languages/greenshot.zxing.ar-SY.ini`
      - [ ] `src/Greenshot.Plugin.Zxing/Languages/greenshot.zxing.ca-CA.ini`
      - [ ] `src/Greenshot.Plugin.Zxing/Languages/greenshot.zxing.cs-CZ.ini`
      - [ ] `src/Greenshot.Plugin.Zxing/Languages/greenshot.zxing.da-DK.ini`
      - [ ] `src/Greenshot.Plugin.Zxing/Languages/greenshot.zxing.de-DE.ini`
      - [ ] `src/Greenshot.Plugin.Zxing/Languages/greenshot.zxing.de-x-franconia.ini`
      - [ ] `src/Greenshot.Plugin.Zxing/Languages/greenshot.zxing.el-GR.ini`
      - [ ] `src/Greenshot.Plugin.Zxing/Languages/greenshot.zxing.en-US.ini`
      - [ ] `src/Greenshot.Plugin.Zxing/Languages/greenshot.zxing.es-ES.ini`
      - [ ] `src/Greenshot.Plugin.Zxing/Languages/greenshot.zxing.et-EE.ini`
      - [ ] `src/Greenshot.Plugin.Zxing/Languages/greenshot.zxing.fa-IR.ini`
      - [ ] `src/Greenshot.Plugin.Zxing/Languages/greenshot.zxing.fi-FI.ini`
      - [ ] `src/Greenshot.Plugin.Zxing/Languages/greenshot.zxing.fr-FR.ini`
      - [ ] `src/Greenshot.Plugin.Zxing/Languages/greenshot.zxing.fr-QC.ini`
      - [ ] `src/Greenshot.Plugin.Zxing/Languages/greenshot.zxing.he-IL.ini`
      - [ ] `src/Greenshot.Plugin.Zxing/Languages/greenshot.zxing.hu-HU.ini`
      - [ ] `src/Greenshot.Plugin.Zxing/Languages/greenshot.zxing.id-ID.ini`
      - [ ] `src/Greenshot.Plugin.Zxing/Languages/greenshot.zxing.it-IT.ini`
      - [ ] `src/Greenshot.Plugin.Zxing/Languages/greenshot.zxing.ja-JP.ini`
      - [ ] `src/Greenshot.Plugin.Zxing/Languages/greenshot.zxing.kab-DZ.ini`
      - [ ] `src/Greenshot.Plugin.Zxing/Languages/greenshot.zxing.ko-KR.ini`
      - [ ] `src/Greenshot.Plugin.Zxing/Languages/greenshot.zxing.lt-LT.ini`
      - [ ] `src/Greenshot.Plugin.Zxing/Languages/greenshot.zxing.lv-LV.ini`
      - [ ] `src/Greenshot.Plugin.Zxing/Languages/greenshot.zxing.nl-NL.ini`
      - [ ] `src/Greenshot.Plugin.Zxing/Languages/greenshot.zxing.nn-NO.ini`
      - [ ] `src/Greenshot.Plugin.Zxing/Languages/greenshot.zxing.pl-PL.ini`
      - [ ] `src/Greenshot.Plugin.Zxing/Languages/greenshot.zxing.pt-BR.ini`
      - [ ] `src/Greenshot.Plugin.Zxing/Languages/greenshot.zxing.pt-PT.ini`
      - [ ] `src/Greenshot.Plugin.Zxing/Languages/greenshot.zxing.ro-RO.ini`
      - [ ] `src/Greenshot.Plugin.Zxing/Languages/greenshot.zxing.ru-RU.ini`
      - [ ] `src/Greenshot.Plugin.Zxing/Languages/greenshot.zxing.sk-SK.ini`
      - [ ] `src/Greenshot.Plugin.Zxing/Languages/greenshot.zxing.sl-SI.ini`
      - [ ] `src/Greenshot.Plugin.Zxing/Languages/greenshot.zxing.sr-RS.ini`
      - [ ] `src/Greenshot.Plugin.Zxing/Languages/greenshot.zxing.sv-SE.ini`
      - [ ] `src/Greenshot.Plugin.Zxing/Languages/greenshot.zxing.tr-TR.ini`
      - [ ] `src/Greenshot.Plugin.Zxing/Languages/greenshot.zxing.uk-UA.ini`
      - [ ] `src/Greenshot.Plugin.Zxing/Languages/greenshot.zxing.va-VA.ini`
      - [ ] `src/Greenshot.Plugin.Zxing/Languages/greenshot.zxing.vi-VN.ini`
      - [ ] `src/Greenshot.Plugin.Zxing/Languages/greenshot.zxing.zh-CN.ini`
      - [ ] `src/Greenshot.Plugin.Zxing/Languages/greenshot.zxing.zh-TW.ini`
    - 📁 `src/Greenshot.Plugin.Zxing/Processing/`
      - [ ] `src/Greenshot.Plugin.Zxing/Processing/BarcodeLayout.cs`
      - [ ] `src/Greenshot.Plugin.Zxing/Processing/DetectedBarcode.cs`
      - [ ] `src/Greenshot.Plugin.Zxing/Processing/ZxingBarcodeGenerator.cs`
      - [ ] `src/Greenshot.Plugin.Zxing/Processing/ZxingCaptureProcessor.cs`
      - [ ] `src/Greenshot.Plugin.Zxing/Processing/ZxingHotspotTransformer.cs`
    - 📁 `src/Greenshot.Plugin.Zxing/Recipes/`
      - [ ] `src/Greenshot.Plugin.Zxing/Recipes/ZxingStep.cs`
    - 📁 `src/Greenshot.Plugin.Zxing/ViewModels/`
      - [ ] `src/Greenshot.Plugin.Zxing/ViewModels/BarcodeEditorViewModel.cs`
      - [ ] `src/Greenshot.Plugin.Zxing/ViewModels/BarcodePanelViewModel.cs`
      - [ ] `src/Greenshot.Plugin.Zxing/ViewModels/BarcodeSectionViewModel.cs`
    - 📁 `src/Greenshot.Plugin.Zxing/Views/`
      - [ ] `src/Greenshot.Plugin.Zxing/Views/BarcodeEditorView.xaml`
      - [ ] `src/Greenshot.Plugin.Zxing/Views/BarcodeEditorView.xaml.cs`
      - [ ] `src/Greenshot.Plugin.Zxing/Views/ZxingConfigurationView.xaml`
      - [ ] `src/Greenshot.Plugin.Zxing/Views/ZxingConfigurationView.xaml.cs`
      - [ ] `src/Greenshot.Plugin.Zxing/Views/ZxingEditorWindow.xaml`
      - [ ] `src/Greenshot.Plugin.Zxing/Views/ZxingEditorWindow.xaml.cs`
    - [ ] `src/Greenshot.Plugin.Zxing/ZxingInsertProvider.cs`
    - [ ] `src/Greenshot.Plugin.Zxing/ZxingPlugin.cs`
  - [ ] `src/Greenshot.sln`
  - [ ] `src/Greenshot.sln.DotSettings`
  - 📁 `src/Greenshot.Tests/`
    - [ ] `src/Greenshot.Tests/app.manifest`
    - 📁 `src/Greenshot.Tests/Capturing/`
      - [ ] `src/Greenshot.Tests/Capturing/CaptureDeviceAudioTests.cs`
      - [ ] `src/Greenshot.Tests/Capturing/CaptureDeviceFormatTests.cs`
      - [ ] `src/Greenshot.Tests/Capturing/CapturePrewarmTests.cs`
      - [ ] `src/Greenshot.Tests/Capturing/LiveCaptureDesktopTests.cs`
    - 📁 `src/Greenshot.Tests/Collage/`
      - [ ] `src/Greenshot.Tests/Collage/CollageBordersTests.cs`
      - [ ] `src/Greenshot.Tests/Collage/CollageCopyTests.cs`
      - [ ] `src/Greenshot.Tests/Collage/CollageEffectsTests.cs`
      - [ ] `src/Greenshot.Tests/Collage/CollageFileTests.cs`
      - [ ] `src/Greenshot.Tests/Collage/CollageGeometryTests.cs`
      - [ ] `src/Greenshot.Tests/Collage/CollageLookTests.cs`
      - [ ] `src/Greenshot.Tests/Collage/CollageOptimizerTests.cs`
      - [ ] `src/Greenshot.Tests/Collage/CollageShapesTests.cs`
      - [ ] `src/Greenshot.Tests/Collage/CollageSizingTests.cs`
      - [ ] `src/Greenshot.Tests/Collage/CollageSmartLayoutTests.cs`
      - [ ] `src/Greenshot.Tests/Collage/CollageSnappingTests.cs`
      - [ ] `src/Greenshot.Tests/Collage/CollageUndoTests.cs`
    - 📁 `src/Greenshot.Tests/Controls/`
      - [ ] `src/Greenshot.Tests/Controls/FileDialogsTests.cs`
    - 📁 `src/Greenshot.Tests/Core/`
      - [ ] `src/Greenshot.Tests/Core/AccessibilityXamlTests.cs`
      - [ ] `src/Greenshot.Tests/Core/BitmapPixelsTests.cs`
      - [ ] `src/Greenshot.Tests/Core/BitmapSourceLoadingTests.cs`
      - [ ] `src/Greenshot.Tests/Core/BoxBlurTests.cs`
      - [ ] `src/Greenshot.Tests/Core/BugReportWindowTests.cs`
      - [ ] `src/Greenshot.Tests/Core/CaptureFeaturesCropTests.cs`
      - [ ] `src/Greenshot.Tests/Core/ClipboardExceptionTests.cs`
      - [ ] `src/Greenshot.Tests/Core/ClipboardTests.cs`
      - [ ] `src/Greenshot.Tests/Core/ConfigurationRestrictionsTests.cs`
      - [ ] `src/Greenshot.Tests/Core/CoreConfigurationCaptureWaitTests.cs`
      - [ ] `src/Greenshot.Tests/Core/CoreConfigurationIfFileExistsTests.cs`
      - [ ] `src/Greenshot.Tests/Core/CoreConfigurationPathNormalizationTests.cs`
      - [ ] `src/Greenshot.Tests/Core/CoreConfigurationTitleFixTests.cs`
      - [ ] `src/Greenshot.Tests/Core/CoreConfigurationTrayClickTests.cs`
      - [ ] `src/Greenshot.Tests/Core/CursorCaptureTests.cs`
      - [ ] `src/Greenshot.Tests/Core/DesktopToastsRegistrationTests.cs`
      - [ ] `src/Greenshot.Tests/Core/DestinationIconsImageSourceTests.cs`
      - [ ] `src/Greenshot.Tests/Core/EditionDefaultsTests.cs`
      - [ ] `src/Greenshot.Tests/Core/EmbeddedResourcesTests.cs`
      - [ ] `src/Greenshot.Tests/Core/ExceptionHelperTests.cs`
      - [ ] `src/Greenshot.Tests/Core/ExportImageMetadataTests.cs`
      - [ ] `src/Greenshot.Tests/Core/FileFormatRegistryTests.cs`
      - [ ] `src/Greenshot.Tests/Core/FilenameHelperTests.cs`
      - [ ] `src/Greenshot.Tests/Core/FileOpenersTests.cs`
      - [ ] `src/Greenshot.Tests/Core/FloatPixelsCopyTests.cs`
      - [ ] `src/Greenshot.Tests/Core/HdrCaptureTests.cs`
      - [ ] `src/Greenshot.Tests/Core/HdrContentTests.cs`
      - [ ] `src/Greenshot.Tests/Core/HdrFileOpenTests.cs`
      - [ ] `src/Greenshot.Tests/Core/HdrToneMapperTests.cs`
      - [ ] `src/Greenshot.Tests/Core/HdrWhiteLevelEasingTests.cs`
      - [ ] `src/Greenshot.Tests/Core/IconBinderTests.cs`
      - [ ] `src/Greenshot.Tests/Core/IconSizingTests.cs`
      - [ ] `src/Greenshot.Tests/Core/ImageEditsTests.cs`
      - [ ] `src/Greenshot.Tests/Core/ImageFileContentTests.cs`
      - [ ] `src/Greenshot.Tests/Core/ImageIOSaveToStreamTests.cs`
      - [ ] `src/Greenshot.Tests/Core/ImageIOTmpFilesTests.cs`
      - [ ] `src/Greenshot.Tests/Core/ImageSharpExifWithoutCodePagesTests.cs`
      - [ ] `src/Greenshot.Tests/Core/InstalledTestApp.cs`
      - [ ] `src/Greenshot.Tests/Core/LanguagePackTests.cs`
      - [ ] `src/Greenshot.Tests/Core/LogSanitizerTests.cs`
      - [ ] `src/Greenshot.Tests/Core/MemoryProfilesTests.cs`
      - [ ] `src/Greenshot.Tests/Core/NotificationLevelTests.cs`
      - [ ] `src/Greenshot.Tests/Core/NotificationServiceProvidersTests.cs`
      - [ ] `src/Greenshot.Tests/Core/NotifyIconTextHelperTests.cs`
      - [ ] `src/Greenshot.Tests/Core/NumberedFileNamesTests.cs`
      - [ ] `src/Greenshot.Tests/Core/PluginUtilsTests.cs`
      - [ ] `src/Greenshot.Tests/Core/PngOptimizerTests.cs`
      - [ ] `src/Greenshot.Tests/Core/PolicyTemplatesTests.cs`
      - [ ] `src/Greenshot.Tests/Core/PooledMemoryTests.cs`
      - [ ] `src/Greenshot.Tests/Core/ResizeImageTests.cs`
      - [ ] `src/Greenshot.Tests/Core/ScreenCaptureTests.cs`
      - [ ] `src/Greenshot.Tests/Core/ScreenPositionTests.cs`
      - [ ] `src/Greenshot.Tests/Core/SettingsDraftsTests.cs`
      - [ ] `src/Greenshot.Tests/Core/SolutionConfigurationTests.cs`
      - [ ] `src/Greenshot.Tests/Core/TestFormHost.cs`
      - [ ] `src/Greenshot.Tests/Core/ToastContentTests.cs`
      - [ ] `src/Greenshot.Tests/Core/WindowsAppHelperTests.cs`
      - [ ] `src/Greenshot.Tests/Core/WindowsGraphicsCaptureTests.cs`
      - [ ] `src/Greenshot.Tests/Core/WindowsGraphicsCaptureVideoTests.cs`
    - 📁 `src/Greenshot.Tests/CustomUploader/`
      - [ ] `src/Greenshot.Tests/CustomUploader/CustomUploaderSettingsViewModelTests.cs`
      - [ ] `src/Greenshot.Tests/CustomUploader/PlaceholderSyntaxTests.cs`
      - [ ] `src/Greenshot.Tests/CustomUploader/ServiceIconTests.cs`
      - [ ] `src/Greenshot.Tests/CustomUploader/UploaderFileTests.cs`
      - [ ] `src/Greenshot.Tests/CustomUploader/UploaderRequestTests.cs`
      - [ ] `src/Greenshot.Tests/CustomUploader/UploaderStoreTests.cs`
    - 📁 `src/Greenshot.Tests/Definitions/`
      - [ ] `src/Greenshot.Tests/Definitions/DefinitionTests.cs`
      - [ ] `src/Greenshot.Tests/Definitions/FileApprovalsTests.cs`
    - 📁 `src/Greenshot.Tests/Destinations/`
      - [ ] `src/Greenshot.Tests/Destinations/ImageSearchTests.cs`
    - 📁 `src/Greenshot.Tests/Editor/`
      - [ ] `src/Greenshot.Tests/Editor/AdornerTests.cs`
      - [ ] `src/Greenshot.Tests/Editor/BarcodeHdrTests.cs`
      - [ ] `src/Greenshot.Tests/Editor/BarcodePanelTests.cs`
      - [ ] `src/Greenshot.Tests/Editor/BidirectionalBindingTests.cs`
      - [ ] `src/Greenshot.Tests/Editor/BlurNoiseTests.cs`
      - [ ] `src/Greenshot.Tests/Editor/CutOutTests.cs`
      - [ ] `src/Greenshot.Tests/Editor/DibFileFormatHandlerSecurityTests.cs`
      - [ ] `src/Greenshot.Tests/Editor/DrawableContainerClipboardTests.cs`
      - [ ] `src/Greenshot.Tests/Editor/EditorOpenBugFixTests.cs`
      - [ ] `src/Greenshot.Tests/Editor/EditorPaintTests.cs`
      - [ ] `src/Greenshot.Tests/Editor/EditorPanelTests.cs`
      - [ ] `src/Greenshot.Tests/Editor/EditorStartupTimingTests.cs`
      - [ ] `src/Greenshot.Tests/Editor/EditorTabStripAccessibilityTests.cs`
      - [ ] `src/Greenshot.Tests/Editor/EditorThemeTests.cs`
      - [ ] `src/Greenshot.Tests/Editor/EffectsPanelTests.cs`
      - [ ] `src/Greenshot.Tests/Editor/ElementStyleClipboardTests.cs`
      - [ ] `src/Greenshot.Tests/Editor/FileFormatHandlerOrderTests.cs`
      - [ ] `src/Greenshot.Tests/Editor/FilterContainerTests.cs`
      - [ ] `src/Greenshot.Tests/Editor/ImageContainerPlacementTests.cs`
      - [ ] `src/Greenshot.Tests/Editor/ObfuscationStrengthTests.cs`
      - [ ] `src/Greenshot.Tests/Editor/RubberBandEditorSmokeTests.cs`
      - [ ] `src/Greenshot.Tests/Editor/RubberBandSelectionTests.cs`
      - [ ] `src/Greenshot.Tests/Editor/ScreenPositionPlacementTests.cs`
      - [ ] `src/Greenshot.Tests/Editor/SurfaceHdrTests.cs`
      - [ ] `src/Greenshot.Tests/Editor/SurfaceInputStateTests.cs`
      - [ ] `src/Greenshot.Tests/Editor/SurfaceInsertElementsTests.cs`
      - [ ] `src/Greenshot.Tests/Editor/SurfaceKeyboardTests.cs`
      - [ ] `src/Greenshot.Tests/Editor/SvgFileFormatHandlerSecurityTests.cs`
      - [ ] `src/Greenshot.Tests/Editor/TiffLoadingTests.cs`
      - [ ] `src/Greenshot.Tests/Editor/WicFileFormatHandlerTests.cs`
    - 📁 `src/Greenshot.Tests/Expressions/`
      - [ ] `src/Greenshot.Tests/Expressions/ConfigVariablesTests.cs`
      - [ ] `src/Greenshot.Tests/Expressions/FolderTemplateTests.cs`
      - [ ] `src/Greenshot.Tests/Expressions/LegacyTemplateConverterTests.cs`
      - [ ] `src/Greenshot.Tests/Expressions/VariableDocumentationTests.cs`
      - [ ] `src/Greenshot.Tests/Expressions/VariableResolverTests.cs`
    - 📁 `src/Greenshot.Tests/ExternalCommand/`
      - [ ] `src/Greenshot.Tests/ExternalCommand/CommandDefinitionTests.cs`
      - [ ] `src/Greenshot.Tests/ExternalCommand/CommandEditorTests.cs`
    - 📁 `src/Greenshot.Tests/Forms/`
      - [ ] `src/Greenshot.Tests/Forms/CaptureKeyRegistryTests.cs`
      - [ ] `src/Greenshot.Tests/Forms/ChecksumValidationTests.cs`
      - [ ] `src/Greenshot.Tests/Forms/FixedSizeCaptureToolTests.cs`
      - [ ] `src/Greenshot.Tests/Forms/HotkeyConfigAndValidationTests.cs`
      - [ ] `src/Greenshot.Tests/Forms/HotspotNumberingTests.cs`
      - [ ] `src/Greenshot.Tests/Forms/ImageHelperAndWpfFormsTests.cs`
      - [ ] `src/Greenshot.Tests/Forms/PanelPlacementTests.cs`
      - [ ] `src/Greenshot.Tests/Forms/PluginWindowsTests.cs`
      - [ ] `src/Greenshot.Tests/Forms/RegionCaptureToolTests.cs`
      - [ ] `src/Greenshot.Tests/Forms/SelectionPreviewOverlayTests.cs`
      - [ ] `src/Greenshot.Tests/Forms/SelfServiceTests.cs`
      - [ ] `src/Greenshot.Tests/Forms/SettingsWindowTests.cs`
      - [ ] `src/Greenshot.Tests/Forms/SetupSectionViewModelTests.cs`
      - [ ] `src/Greenshot.Tests/Forms/ThemedMenuTests.cs`
      - [ ] `src/Greenshot.Tests/Forms/ThemePaletteTests.cs`
      - [ ] `src/Greenshot.Tests/Forms/UserInteractionWindowsTests.cs`
      - [ ] `src/Greenshot.Tests/Forms/ZoomerPlacementTests.cs`
    - 📁 `src/Greenshot.Tests/GreenBoard/`
      - [ ] `src/Greenshot.Tests/GreenBoard/ArrowGeometryTests.cs`
      - [ ] `src/Greenshot.Tests/GreenBoard/ClockParsingTests.cs`
      - [ ] `src/Greenshot.Tests/GreenBoard/ExportBitmapTests.cs`
      - [ ] `src/Greenshot.Tests/GreenBoard/KeyMapTests.cs`
    - [ ] `src/Greenshot.Tests/Greenshot.Tests.csproj`
    - 📁 `src/Greenshot.Tests/Helpers/`
      - [ ] `src/Greenshot.Tests/Helpers/GreenshotCommandLineTests.cs`
      - [ ] `src/Greenshot.Tests/Helpers/RestartManagerHelperTests.cs`
      - [ ] `src/Greenshot.Tests/Helpers/StartupHelperTests.cs`
    - 📁 `src/Greenshot.Tests/Http/`
      - [ ] `src/Greenshot.Tests/Http/CertificateValidatorTests.cs`
      - [ ] `src/Greenshot.Tests/Http/FakeHttpHandler.cs`
      - [ ] `src/Greenshot.Tests/Http/HttpContentsTests.cs`
      - [ ] `src/Greenshot.Tests/Http/HttpServiceTests.cs`
      - [ ] `src/Greenshot.Tests/Http/ImageDownloaderTests.cs`
      - [ ] `src/Greenshot.Tests/Http/ServerSignInTests.cs`
      - [ ] `src/Greenshot.Tests/Http/SiteIconTests.cs`
    - 📁 `src/Greenshot.Tests/ImageSharpDrawing/`
      - [ ] `src/Greenshot.Tests/ImageSharpDrawing/CutAndCursorDrawingTests.cs`
      - [ ] `src/Greenshot.Tests/ImageSharpDrawing/CutDrawingTests.cs`
      - [ ] `src/Greenshot.Tests/ImageSharpDrawing/ElementDrawingTests.cs`
      - [ ] `src/Greenshot.Tests/ImageSharpDrawing/TurnedDrawingTests.cs`
    - [ ] `src/Greenshot.Tests/InteractiveDesktopFactAttribute.cs`
    - 📁 `src/Greenshot.Tests/Ipc/`
      - [ ] `src/Greenshot.Tests/Ipc/AiRecipeIpcHandlerTests.cs`
      - [ ] `src/Greenshot.Tests/Ipc/AiToolAccessTests.cs`
      - [ ] `src/Greenshot.Tests/Ipc/CliProtocolTests.cs`
      - [ ] `src/Greenshot.Tests/Ipc/CommandlineArgumentBinderTests.cs`
      - [ ] `src/Greenshot.Tests/Ipc/ExtensionOriginPolicyTests.cs`
      - [ ] `src/Greenshot.Tests/Ipc/GreenshotProxyIntegrationTests.cs`
      - [ ] `src/Greenshot.Tests/Ipc/ImportCaptureTests.cs`
      - [ ] `src/Greenshot.Tests/Ipc/IpcRequestContextTests.cs`
      - [ ] `src/Greenshot.Tests/Ipc/IpcSecurityDispatcherTests.cs`
      - [ ] `src/Greenshot.Tests/Ipc/NamedPipeIpcTests.cs`
      - [ ] `src/Greenshot.Tests/Ipc/PipedChildProcess.cs`
    - [ ] `src/Greenshot.Tests/JsonNodeTestExtensions.cs`
    - 📁 `src/Greenshot.Tests/Native/`
      - [ ] `src/Greenshot.Tests/Native/ProcessHelperTests.cs`
      - [ ] `src/Greenshot.Tests/Native/Win10OcrProviderTests.cs`
    - 📁 `src/Greenshot.Tests/Ocr/`
      - [ ] `src/Greenshot.Tests/Ocr/ApplicationTextTests.cs`
      - [ ] `src/Greenshot.Tests/Ocr/OcrBoxTests.cs`
      - [ ] `src/Greenshot.Tests/Ocr/OcrEngineSelectorTests.cs`
      - [ ] `src/Greenshot.Tests/Ocr/OcrPartsTests.cs`
    - 📁 `src/Greenshot.Tests/Plugins/`
      - [ ] `src/Greenshot.Tests/Plugins/ConfluenceClientTests.cs`
      - [ ] `src/Greenshot.Tests/Plugins/JiraClientTests.cs`
      - [ ] `src/Greenshot.Tests/Plugins/PdfDocumentWriterTests.cs`
      - [ ] `src/Greenshot.Tests/Plugins/PluginSignatureGateTests.cs`
      - [ ] `src/Greenshot.Tests/Plugins/TestPluginServices.cs`
      - [ ] `src/Greenshot.Tests/Plugins/ZxingCaptureReaderTests.cs`
      - [ ] `src/Greenshot.Tests/Plugins/ZxingInsertProviderTests.cs`
    - 📁 `src/Greenshot.Tests/RapidOcr/`
      - [ ] `src/Greenshot.Tests/RapidOcr/RapidOcrDownloadViewModelTests.cs`
      - [ ] `src/Greenshot.Tests/RapidOcr/RapidOcrFilesTests.cs`
      - [ ] `src/Greenshot.Tests/RapidOcr/RapidOcrPipelineTests.cs`
      - [ ] `src/Greenshot.Tests/RapidOcr/RemoteZipTests.cs`
    - 📁 `src/Greenshot.Tests/Recipes/`
      - [ ] `src/Greenshot.Tests/Recipes/CaptureFlowImagesTests.cs`
      - [ ] `src/Greenshot.Tests/Recipes/CommandlineTriggerAndStdoutTests.cs`
      - [ ] `src/Greenshot.Tests/Recipes/CommandRunnerTests.cs`
      - [ ] `src/Greenshot.Tests/Recipes/DagExecutionEngineTests.cs`
      - [ ] `src/Greenshot.Tests/Recipes/DelayStepTests.cs`
      - [ ] `src/Greenshot.Tests/Recipes/DestinationDispatcherGreenshotFormatTests.cs`
      - [ ] `src/Greenshot.Tests/Recipes/DrawableItemViewModelTests.cs`
      - [ ] `src/Greenshot.Tests/Recipes/EditorAnnotationImporterTests.cs`
      - [ ] `src/Greenshot.Tests/Recipes/ExampleRecipeTests.cs`
      - [ ] `src/Greenshot.Tests/Recipes/ExportLogTests.cs`
      - [ ] `src/Greenshot.Tests/Recipes/ExpressionEvaluationOnceTests.cs`
      - [ ] `src/Greenshot.Tests/Recipes/ExternalCommandResultTests.cs`
      - [ ] `src/Greenshot.Tests/Recipes/FileDestinationAskForFilenameTests.cs`
      - [ ] `src/Greenshot.Tests/Recipes/LiveSelectionTests.cs`
      - [ ] `src/Greenshot.Tests/Recipes/MockTestStep.cs`
      - [ ] `src/Greenshot.Tests/Recipes/PayloadAndSurfaceCloningTests.cs`
      - [ ] `src/Greenshot.Tests/Recipes/PreSuppliedPayloadTests.cs`
      - [ ] `src/Greenshot.Tests/Recipes/RecipeApprovalTests.cs`
      - [ ] `src/Greenshot.Tests/Recipes/RecipeCatalogTests.cs`
      - [ ] `src/Greenshot.Tests/Recipes/RecipeConfigurationAndEditorTests.cs`
      - [ ] `src/Greenshot.Tests/Recipes/RecipeContractAndStderrTests.cs`
      - [ ] `src/Greenshot.Tests/Recipes/RecipeDrawableRegistryTests.cs`
      - [ ] `src/Greenshot.Tests/Recipes/RecipeExpressionHelpTests.cs`
      - [ ] `src/Greenshot.Tests/Recipes/RecipeExpressionsTests.cs`
      - [ ] `src/Greenshot.Tests/Recipes/RecipeExtensionTests.cs`
      - [ ] `src/Greenshot.Tests/Recipes/RecipeManagerAndActivationTests.cs`
      - [ ] `src/Greenshot.Tests/Recipes/RecipeModelTests.cs`
      - [ ] `src/Greenshot.Tests/Recipes/RecipeOptionTests.cs`
      - [ ] `src/Greenshot.Tests/Recipes/RecipeOptionTypeTests.cs`
      - [ ] `src/Greenshot.Tests/Recipes/RecipeSchemaTests.cs`
      - [ ] `src/Greenshot.Tests/Recipes/RecipeTranslationTests.cs`
      - [ ] `src/Greenshot.Tests/Recipes/RecipeTriggerSettingTests.cs`
      - [ ] `src/Greenshot.Tests/Recipes/RecipeValidationErrorItemTests.cs`
      - [ ] `src/Greenshot.Tests/Recipes/RecipeValidatorTests.cs`
      - [ ] `src/Greenshot.Tests/Recipes/SetMetadataStepTests.cs`
      - [ ] `src/Greenshot.Tests/Recipes/SingleNodeRunner.cs`
      - [ ] `src/Greenshot.Tests/Recipes/StepContractTests.cs`
      - [ ] `src/Greenshot.Tests/Recipes/TrayClickRecipesTests.cs`
      - [ ] `src/Greenshot.Tests/Recipes/TriggerIntegrationTests.cs`
      - [ ] `src/Greenshot.Tests/Recipes/TriggerRecipePreparerTests.cs`
      - [ ] `src/Greenshot.Tests/Recipes/UsedDestinationsTests.cs`
      - [ ] `src/Greenshot.Tests/Recipes/UserPromptEditorAndTranslationTests.cs`
    - 📁 `src/Greenshot.Tests/SelfService/`
      - [ ] `src/Greenshot.Tests/SelfService/LogSearchTests.cs`
      - [ ] `src/Greenshot.Tests/SelfService/OutputPathCheckTests.cs`
    - 📁 `src/Greenshot.Tests/Serialization/`
      - [ ] `src/Greenshot.Tests/Serialization/JsonNetCompatibilityTests.cs`
    - 📁 `src/Greenshot.Tests/Stamps/`
      - [ ] `src/Greenshot.Tests/Stamps/StampLibraryTests.cs`
      - [ ] `src/Greenshot.Tests/Stamps/StampProviderTests.cs`
    - [ ] `src/Greenshot.Tests/TestCollections.cs`
    - 📁 `src/Greenshot.Tests/TestData/`
      - 📁 `src/Greenshot.Tests/TestData/JsonNet/`
        - [ ] `src/Greenshot.Tests/TestData/JsonNet/extension-ext_border.gsrecipe.json`
        - [ ] `src/Greenshot.Tests/TestData/JsonNet/extension-ext_caption.gsrecipe.json`
        - [ ] `src/Greenshot.Tests/TestData/JsonNet/extension-ext_dropshadow.gsrecipe.json`
        - [ ] `src/Greenshot.Tests/TestData/JsonNet/ipc-frames.txt`
        - [ ] `src/Greenshot.Tests/TestData/JsonNet/recipes.gsrecipe.json`
        - [ ] `src/Greenshot.Tests/TestData/JsonNet/trust-store.json`
        - [ ] `src/Greenshot.Tests/TestData/JsonNet/uploader-store.txt`
      - 📁 `src/Greenshot.Tests/TestData/Recipes/`
        - [ ] `src/Greenshot.Tests/TestData/Recipes/extension-border.gsrecipe.json`
        - [ ] `src/Greenshot.Tests/TestData/Recipes/extension-caption.gsrecipe.json`
        - [ ] `src/Greenshot.Tests/TestData/Recipes/extension-dropshadow.gsrecipe.json`
        - [ ] `src/Greenshot.Tests/TestData/Recipes/recipes.gsrecipe.json`
      - 📁 `src/Greenshot.Tests/TestData/Sxcu/`
        - [ ] `src/Greenshot.Tests/TestData/Sxcu/discord-webhook.sxcu`
        - [ ] `src/Greenshot.Tests/TestData/Sxcu/litterbox-1h.sxcu`
        - [ ] `src/Greenshot.Tests/TestData/Sxcu/sharex-export.sxcu`
    - [ ] `src/Greenshot.Tests/TestEnvironment.cs`
    - [ ] `src/Greenshot.Tests/TestModuleInitializer.cs`
    - 📁 `src/Greenshot.Tests/Threading/`
      - [ ] `src/Greenshot.Tests/Threading/CaptureFlowRunnerTests.cs`
      - [ ] `src/Greenshot.Tests/Threading/HousekeepingServiceTests.cs`
      - [ ] `src/Greenshot.Tests/Threading/StaWorkerTests.cs`
      - [ ] `src/Greenshot.Tests/Threading/StrictTestUiDispatcher.cs`
      - [ ] `src/Greenshot.Tests/Threading/UiDispatcherTests.cs`
      - [ ] `src/Greenshot.Tests/Threading/UserQuestionsTests.cs`
    - 📁 `src/Greenshot.Tests/Wpf/`
      - [ ] `src/Greenshot.Tests/Wpf/SliderValueBoxTests.cs`
  - [ ] `src/NuGet.config`
  - [ ] `src/version.json`
- 📁 `tools/`
  - 📁 `tools/build-runner/`
    - [ ] `tools/build-runner/Start-BuildRunner.ps1`
  - 📁 `tools/website/`
    - 📁 `tools/website/recipes/`
      - [ ] `tools/website/recipes/build_pages.py`
      - [ ] `tools/website/recipes/index.html`
      - [ ] `tools/website/recipes/recipe.html`
      - [ ] `tools/website/recipes/recipes.css`

## Catatan pembacaan terverifikasi

| File | Blob SHA | Baris | Karakter | Kutipan baris terakhir |
|---|---|---:|---:|---|
| `src/Greenshot.Base/Http/HttpService.cs` | `9feaab3574f199dcb527bc69fecfe44c1ea24a6e` | 295 | 14580 | "" (baris terakhir kosong) |
| `src/Greenshot.Base/Core/CredentialStore.cs` | `9eafbcdbeeba804a26847815ec0743d1455430c3` | 155 | 6388 | "" (baris terakhir kosong) |
| `src/Greenshot.Base/Core/LogSanitizer.cs` | `251005e84adc59359122596fbfed92987fa46ece` | 117 | 4676 | "" (baris terakhir kosong) |
| `src/Greenshot.Base/Core/OAuth/LocalJsonReceiver.cs` | `298c33decd51f9d28a88d098b4d74e9573f522d2` | 165 | 6825 | "" (baris terakhir kosong) |
| `src/Greenshot.Base/Core/OAuth/LocalServerCodeReceiver.cs` | `874255a3ea824fb606e9ef3597d18be9aefc8502` | 202 | 7631 | "" (baris terakhir kosong) |
| `src/Greenshot.Base/Core/OAuth/OAuth2Helper.cs` | `7781a7144f9fb5edb47aadc5a141c04fb2682125` | 378 | 16754 | "" (baris terakhir kosong) |
| `src/Greenshot.Base/Http/CertificateValidator.cs` | `9f3597183035dbca41f2399ff83debc954eebd6d` | 181 | 7440 | "" (baris terakhir kosong) |
| `src/Greenshot.Base/Core/OAuth/OAuth2Settings.cs` | `f1156cf45e3c1643f630c6aab7f9ac89cf77b325` | 142 | 5087 | `}` |
| `src/Greenshot/Helpers/UpdateService.cs` | `dfb7cf2749fab8a5f143d80b9048b3c223170c53` | 420 | 17458 | `}` |
| `src/Greenshot.Base/Core/LogHelper.cs` | `6fa0a57211fdfeb2b2d09a92bd659abf6947d486` | 237 | 8870 | `}` |
| `src/Greenshot.Base/Core/CoreConfigurationImpl.cs` | `3ae1285bebb3fb893a099725bd24188cd71c03b2` | 630 | 27785 | "" (baris terakhir kosong) |
| `src/Greenshot.Base/Core/ICoreConfiguration.cs` | `c9cc7a30c3e579215ffdfa83e7e9902ce2b241a1` | 605 | 32990 | "" (baris terakhir kosong) |
| `src/Greenshot.Base/Http/ServerSignIn.cs` | `f18149a45ead4f7e746d74ba38a0e7945abae676` | 335 | 14114 | "" (baris terakhir kosong) |
| `src/Greenshot/SelfService/Imgur/ImgurApi.cs` | `de3aa70f12f9cd01cef8ea6be79cc9bb96e7490a` | 143 | 6529 | "" (baris terakhir kosong) |
| `src/Greenshot/Shell/GreenshotApplication.cs` | `bd528a887e11971065d70a722399f20ca926b2ac` | 319 | 14217 | "" (baris terakhir kosong) |
| `src/Greenshot/Shell/GreenshotShell.cs` | `b8be09ce12fe3d847c730dea49052aa92e6d9939` | 710 | 29570 | "" (baris terakhir kosong) |
| `src/Greenshot/Plugins/PluginSignatureGate.cs` | `dea7b52b7e8b384877cf5d60cda7b84cdfac8eed` | 252 | 10252 | "" (baris terakhir kosong) |
| `src/Greenshot.Plugin.ExternalCommand/Running/CommandRunner.cs` | `f51c3a73d76a36b1ee527ec7952532f8d292d25d` | 403 | 18028 | "" (baris terakhir kosong) |
| `src/Greenshot.Plugin.ExternalCommand/Running/CommandDefinition.cs` | `a1f9a1cc12171698bbae63ef5a7a1787292ddde0` | 338 | 14486 | "" (baris terakhir kosong) |
| `src/Greenshot.Plugin.ExternalCommand/Recipes/ExternalCommandStep.cs` | `7c9d466a0c9e66e4d94a5d0bdde31638b8ce215f` | 361 | 21707 | "" (baris terakhir kosong) |
| `src/Greenshot/Recipes/Approval/RecipeApprovalPolicy.cs` | `dc195a12b3a79d7799cef5e62bc51c368148bba5` | 116 | 4871 | "" (baris terakhir kosong) |
| `src/Greenshot/Recipes/Approval/RecipeTrustStore.cs` | `87d41cdb623d9bc6694d8028a25a7b2427b6569c` | 295 | 12221 | "" (baris terakhir kosong) |
| `src/Greenshot/Recipes/Approval/RecipeApprovalMode.cs` | `08f6a5ab6227642eb51ecb7c5332bb6e298831dd` | 35 | 1190 | "" (baris terakhir kosong) |


| `src/Greenshot/Recipes/RecipeManager.cs` | `c78c18471f2dc83a6e88f6b5056797f6fdf99226` | 976 | 47687 | "" (baris terakhir kosong) |
| `src/Greenshot/Recipes/RecipeManager.RecipeFiles.cs` | `3e4622fc2cd9af6add90a4089c33dd87f1029642` | 962 | 43391 | "" (baris terakhir kosong) |
| `src/Greenshot-Installer/includes/tasks-icons-reg.iss` | `3c1db26068afc320aa200ef07eb0213c628e1b92` | 346 | 39914 | "" (baris terakhir kosong) |

| `src/Greenshot.Mcp/Program.cs` | `164f2828abb46c159c3fc217517518dbe83617ba` | 70 | 3522 | "" (baris terakhir kosong) |
| `src/Greenshot.Mcp/Greenshot.Mcp.csproj` | `5b4264af8137f81d30d4b9b451fa7ac5e62df4b0` | 41 | 1742 | "" (baris terakhir kosong) |
| `src/Greenshot/Ai/McpServerStatus.cs` | `02be95438ae946043500068e524f3c35770f7c3a` | 125 | 4945 | "" (baris terakhir kosong) |
| `src/Greenshot.Mcp/GreenshotConnection.cs` | `26fc919926db74bf101c11adb1e5e9ededf05d1a` | 276 | 12522 | "" (baris terakhir kosong) |
| `src/Greenshot.Mcp/GreenshotTools.cs` | `165a26b63bf458913ed744beb492d4b5a06e0f02` | 160 | 6777 | "" (baris terakhir kosong) |
| `src/Greenshot.Mcp/GreenshotWatch.cs` | `ad68e5ec49567cadaf528b1c449beae4bd1d818d` | 160 | 6146 | "" (baris terakhir kosong) |
| `src/Greenshot.Mcp/RecipeToolSync.cs` | `c63f59f24852146d45ebce0a0b97f758d2059d6f` | 158 | 6233 | "" (baris terakhir kosong) |
| `src/Greenshot.Mcp/RecipeTool.cs` | `e9c99d91e52a5daac04abe3a9d14f85608d853cf` | 239 | 9395 | "" (baris terakhir kosong) |
| `src/Greenshot.Mcp/RecipeAuthoringTools.cs` | `230e38ea9236740807ac4666a3109edc1bc2c28b` | 164 | 9944 | "" (baris terakhir kosong) |
| `src/Greenshot/Ai/AiToolCaller.cs` | `b3a5ea0a15f7d6d5c489396369b4efcfc12913da` | 315 | 13296 | "" (baris terakhir kosong) |
| `src/Greenshot/Ai/AiToolIpcHandler.cs` | `95e56d761f2254902b9046102f9b91a76c87fbf7` | 417 | 18406 | "" (baris terakhir kosong) |
| `src/Greenshot/Ipc/IpcSecurityDispatcher.cs` | `0524780fe3e91a66d2de5844ec548e4d1b3eefa1` | 1650 | 70069 | "" (baris terakhir kosong) |
| `src/Greenshot/Ipc/IpcRequestContext.cs` | `200808ab2b004590eeccf8b702f52d400925a9f8` | 347 | 15062 | "" (baris terakhir kosong) |
| `src/Greenshot/Ai/AiToolCapture.cs` | `4854f9a83962e9035ca7425c9ae8f93c43f4af10` | 215 | 8828 | "" (baris terakhir kosong) |
| `src/Greenshot/Ai/AiWindowRefs.cs` | `0ded7a90bec50325cca264e4a08b9756be65f47d` | 243 | 9133 | "" (baris terakhir kosong) |
| `src/Greenshot/GreenshotMain.cs` | `edf1509ba73da50c1d1c7c16b06a2f06af7effa4` | 258 | 11194 | `} ` |
| `src/Greenshot-Installer/includes/plugins/all-plugins.iss` | `91901045fb34739803571c720ad3cb656182eb11` | 15 | 432 | "" (baris terakhir kosong) |
| `src/Greenshot-Installer/includes/plugins/customuploader.iss` | `d5c85e89ce5761061cffc0fe98790c22e5d030bb` | 12 | 740 | "" (baris terakhir kosong) |
| `src/Greenshot-Installer/includes/plugins/externalcommand.iss` | `d382408b508f547e753d107c547abc96a40170b8` | 27 | 1565 | "" (baris terakhir kosong) |
| `src/Greenshot/Views/BugReportWindow.xaml.cs` | `4f4491cfeaba260f2e5aa263639d6b5af3128f67` | 139 | 5189 | "" (baris terakhir kosong) |
| `src/Greenshot/Views/BugReportWindow.xaml` | `0fe831736efdc2c088793d241289042e44b86274` | 370 | 23458 | "" (baris terakhir kosong) |
| `src/Greenshot/Views/ErrorDetailsWindow.xaml.cs` | `ed465287942f4b0ea9095c5bc9e1ada969d0ba21` | 65 | 2390 | "" (baris terakhir kosong) |

| `src/Greenshot.Plugin.ExternalCommand/Destinations/ExternalCommandDestination.cs` | `72f22bc2795aa097d8712e056ee16485defce8a8` | 206 | 9453 | "" (baris terakhir kosong) |
| `src/Greenshot.Plugin.ExternalCommand/ExternalCommandPlugin.cs` | `d1f410b10fc341462ae7756bdab24b260f4b1e8b` | 175 | 7503 | "" (baris terakhir kosong) |
| `src/Greenshot.Plugin.ExternalCommand/ExternalCommandConfigurationImpl.cs` | `bb546d4dc0dc5141d06a9f577ff325561f319f58` | 49 | 2113 | "" (baris terakhir kosong) |
| `src/Greenshot.Plugin.ExternalCommand/Running/CommandDefinitions.cs` | `d7167561dd14f7b99dffa7e3a56049c60cd8b312` | 346 | 16267 | "" (baris terakhir kosong) |
| `src/Greenshot.Plugin.ExternalCommand/Running/InstalledApps.cs` | `239e388b74d0f30bae0aa5e1f47a4e3085f43d2e` | 284 | 12769 | "" (baris terakhir kosong) |
| `src/Greenshot.Base/Core/WindowsAppLauncher.cs` | `6e486ea5d426a197a12b611e0c6ba3c149fd59f3` | 171 | 7361 | "" (baris terakhir kosong) |

| `src/Greenshot/Destinations/ImageSearch/FormPostPage.cs` | `41b1563aa5121cf7b71ee0c4b18510039366633b` | 92 | 4332 | "" (baris terakhir kosong) |

| `src/Greenshot.Base/Core/ClipboardHelper.cs` | `c90c6473f7a1c377e3dd4bc43ade2e09f7927250` | 1117 | 50371 | "" (baris terakhir kosong) |
| `src/Greenshot.Base/Core/FileFormat/ExportImageMetadata.cs` | `d816521325e25df92336391db7d4661f196ff453` | 411 | 18836 | "" (baris terakhir kosong) |
| `src/Greenshot.Base/Core/EnvironmentInfo.cs` | `4d0c31ff79eb8adb6e0fefeed36b8c2e5cfc7615` | 290 | 9829 | "" (baris terakhir kosong) |

| `src/Greenshot/SelfService/Imgur/IImgurConfiguration.cs` | `4c507d0033fb558636279c056add9aac2eec9eea` | 43 | 1701 | "" (baris terakhir kosong) |
| `src/Greenshot/SelfService/ViewModels/ImgurUploadViewModel.cs` | `b2885f706d0e5e32c2eb5d3593c749fd9c19fdae` | 98 | 2964 | "" (baris terakhir kosong) |
| `src/Greenshot/SelfService/ViewModels/ImgurSectionViewModel.cs` | `e7630091af77396372fdfdd0a0a2ce42bebb9bcd` | 161 | 6516 | "" (baris terakhir kosong) |
| `src/Greenshot/SelfService/Views/ImgurUploadsView.xaml` | `94d61ff2950ae16e1fe546fe6865f792aaa796f6` | 52 | 3417 | "" (baris terakhir kosong) |
| `src/Greenshot/SelfService/Views/ImgurUploadsView.xaml.cs` | `74f8585743ae586b05df7c508be3860e8a046f47` | 115 | 4259 | "" (baris terakhir kosong) |
| `src/Greenshot/Recipes/Catalog/RecipeCatalogClient.cs` | `18e1f62ed0767631f4f724a7f3c94c7b359e5a4b` | 190 | 8153 | "" (baris terakhir kosong) |
| `src/Greenshot/Recipes/Catalog/RecipeCatalogSignature.cs` | `fb8be1e4c82b27136b0dad65a1186555c0752c23` | 180 | 7341 | "" (baris terakhir kosong) |
| `src/Greenshot/Recipes/Catalog/RecipeCatalogService.cs` | `1f4ac85475ad17c7b481e710b05d5b1578dae7c5` | 44 | 1848 | "" (baris terakhir kosong) |
| `src/Greenshot/Recipes/Catalog/RecipeCatalogInstaller.cs` | `a350d5705f90311830f214a00377af2d118d7601` | 631 | 30259 | "" (baris terakhir kosong) |

| `src/Greenshot/Destinations/ClipboardDestination.cs` | `46d511c4a2e5d2e7f0ea4852a22cec139e9f9666` | 58 | 2451 | "" (baris terakhir kosong) |
| `src/Greenshot/Destinations/EmailDestination.cs` | `316dff21eeb8d1a7d5131110093eb47119b6516e` | 75 | 3490 | "" (baris terakhir kosong) |
| `src/Greenshot/Helpers/MailHelper.cs` | `a80f1d1b922793610aef208a9e73905e23c727de` | 582 | 21674 | `}` |
| `src/Greenshot.Base/Http/HttpContents.cs` | `cc9cf235e0b8d546e27e2c209b60ede935f92f83` | 150 | 6543 | "" (baris terakhir kosong) |
| `src/Greenshot.Base/Http/ImageDownloader.cs` | `5a7058c17a4677d9dce49405dd60dcc302237b48` | 174 | 8422 | "" (baris terakhir kosong) |
| `src/Greenshot.Base/Http/ServerCredentials.cs` | `9eea9bb62ce9aa46ec41d3f4225e12b336f99168` | 69 | 2541 | "" (baris terakhir kosong) |
| `src/Greenshot.Base/Recipes/Sources/ClipboardCaptureSource.cs` | `cc4a1f8d9acf25395252074ca70810ee5f3b49fd` | 56 | 2136 | "" (baris terakhir kosong) |
| `src/Greenshot.Base/Recipes/Sources/FileCaptureSource.cs` | `bd682a4277e0a7aa5b4d2c18f216a26d059dc947` | 252 | 10827 | "" (baris terakhir kosong) |
| `src/Greenshot.Base/Recipes/Sources/CurrentEditorCaptureSource.cs` | `8077bd85a58858ea869af0baab57851083964481` | 83 | 3193 | "" (baris terakhir kosong) |

| `src/Greenshot.Plugin.Office/Destinations/OutlookDestination.cs` | `4b1ba0eb398748075adeea6b1973ffe2ad7a71fe` | 165 | 7544 | "" (baris terakhir kosong) |
| `src/Greenshot.Plugin.Office/OfficeExport/OutlookEmailExporter.cs` | `83782ecd1f1633bed42dc205c8fcdb2189288cd8` | 533 | 25288 | `}` |

## Temuan berdampak pada pengguna harian

### Potensi kehilangan screenshot karena overwrite tanpa konfirmasi

- **Dampak:** saat menyimpan lewat destination tanpa dialog (**FileDefault**) atau recipe yang menyimpan ke path otomatis, file yang sudah ada dapat ditimpa tanpa konfirmasi. Ini dapat menghilangkan screenshot sebelumnya.
- **Penyebab:** pola lama default yang dikonversi menjadi nama file memakai waktu sampai detik (`yyyy-MM-dd HH_mm_ss`) ditambah judul jendela, tanpa counter unik. `ICoreConfiguration.OutputFileIfExists` memiliki default `Overwrite`. Di `FileDestination.ExportAsync`, file yang sudah ada pada path yang dihasilkan dapat langsung ditimpa saat mode itu aktif.
- **Kondisi:** risiko ini muncul bila dua capture menghasilkan nama dan folder yang sama (misalnya dari jendela bertitel sama pada detik yang sama), atau bila pola nama/path kustom berulang. Destination default keseluruhan adalah `Picker`, jadi ini bukan bukti bahwa setiap capture otomatis ditimpa; risikonya berlaku saat pengguna/recipe memilih penyimpanan tanpa dialog.
- **Pencegahan:** ubah `OutputFileIfExists` menjadi `AddNumber` (paling aman untuk menghindari tabrakan nama) atau `Ask`; alternatifnya tambahkan `${counter.global}` ke pola nama file.

### Privasi: Image Search Yandex membuat gambar dapat diakses lewat tautan publik

- **Dampak:** screenshot yang dikirim lewat Yandex Image Search disimpan di alamat publik; siapa pun yang memperoleh tautannya dapat melihat gambar tersebut. Jangan gunakan untuk screenshot berisi dokumen, akun, informasi pribadi, atau data kerja rahasia.
- **Kondisi:** hanya terjadi jika pengguna memilih destination beta `ImageSearch`, memilih Yandex, lalu menyetujui dialog pengiriman. Bukan proses otomatis saat capture biasa. Bing juga menerima gambar hanya setelah dialog konfirmasi.
- **Pencegahan:** jangan pilih Yandex untuk gambar sensitif; destination `ImageSearch` dapat dinonaktifkan/diblokir melalui pengaturan destination atau kebijakan.

### Installer Windows 11 mematikan shortcut Print Screen bawaan

- **Dampak:** pada Windows 11, pemasangan dengan tipe `default` dapat mematikan shortcut Print Screen bawaan Snipping Tool. Aplikasi Snipping Tool tidak dihapus, tetapi tombol yang biasa membuka Snipping Tool tidak lagi menjalankan perilaku sebelumnya.
- **Penyebab:** `src/Greenshot-Installer/includes/core-files.iss` memasukkan komponen `disablesnippingtool` ke tipe `default`, `full`, dan `custom`. Komponen tersebut tidak diberi flag `unchecked`, sehingga terpilih secara default. `src/Greenshot-Installer/includes/tasks-icons-reg.iss` menulis nilai `HKCU\Control Panel\Keyboard\PrintScreenKeyForSnippingEnabled=0`.
- **Kondisi:** hanya Windows 11 dan hanya ketika komponen itu terpilih. Pada tipe instalasi Custom, pengguna dapat menghapus centang komponen **Disable Win11 default PrtScr snipping tool**.
- **Pencegahan:** gunakan tipe Custom dan jangan pilih komponen tersebut bila masih mengandalkan shortcut Print Screen Snipping Tool.

### Isi clipboard tergantikan setelah menyimpan ke File

- **Dampak:** setelah screenshot berhasil disimpan ke destination File, teks atau gambar yang sebelumnya ada di clipboard Windows dapat tergantikan oleh path file yang baru disimpan. Ini menghilangkan isi clipboard sebelumnya (yang biasanya hanya tersimpan sementara), bukan menghapus file sumber.
- **Penyebab:** `FileDestination.ExportAsync` menulis `fullPath` ke clipboard setelah save berhasil ketika `OutputFileCopyPathToClipboard` bernilai true. `ICoreConfiguration` menetapkan default opsi itu ke `true`.
- **Kondisi:** hanya ketika memakai destination File; destination default keseluruhan adalah Picker, sehingga efek ini bukan berarti setiap capture otomatis mengubah clipboard. Ia terjadi setelah pengguna memilih/menjalankan penyimpanan file.
- **Pencegahan:** set `OutputFileCopyPathToClipboard=false` bila tidak ingin Greenshot mengganti clipboard setelah penyimpanan.
### Privasi: upload Box membuat shared link berakses open secara default

- **Dampak:** ketika pengguna mengirim screenshot ke Box, Greenshot meminta Box membuat shared link dengan akses `open`. Menurut dokumentasi Box, akses `open` mengizinkan siapa pun yang memiliki tautan untuk mengakses item tersebut. Untuk screenshot berisi dokumen, akun, informasi pribadi, atau data kerja, ini berisiko membagikan isi capture ke pihak di luar akun.
- **Penyebab:** properti `IBoxConfiguration.UseSharedLink` memiliki default `true`. Dalam `BoxUtils.UploadToBoxAsync`, ketika properti ini aktif, Greenshot mengirim `{"shared_link": {"access": "open"}}` ke API Box. `BoxPlugin.UploadAsync` juga menyalin URL hasil upload ke clipboard secara default melalui `AfterUploadLinkToClipBoard=true`.
- **Masalah tambahan:** halaman pengaturan Box yang dibaca hanya menampilkan format upload dan opsi menyalin tautan ke clipboard; tidak ada kontrol UI untuk mematikan `UseSharedLink`. Nilainya dapat diatur melalui konfigurasi INI, tetapi bukan melalui pengaturan normal yang disediakan halaman tersebut.
- **Kondisi:** upload tetap memerlukan pengguna memilih destination Box atau menjalankan recipe Box, serta mengotorisasi akun Box. Ini bukan upload otomatis saat capture biasa. Kebijakan administrator Box dapat membatasi tingkat akses efektif, tetapi aplikasi tetap meminta akses `open`.
- **Pencegahan:** jangan gunakan Box destination untuk capture sensitif pada konfigurasi default. Bila Box tetap dipakai, set `UseSharedLink=false` pada bagian `[Box]` di file konfigurasi sebelum mengunggah screenshot sensitif.
- **Referensi perilaku API:** [Box — Securing Shared Links](https://support.box.com/hc/en-us/articles/360043696954-Securing-Shared-Links).

- Integrasi Jira: setelah pengguna sign-in, plugin memasang pemantau perubahan judul semua jendela. Pemantau mencocokkan pola kunci tiket terhadap daftar proyek Jira milik akun yang tersambung; hanya kunci tiket yang cocok yang dipakai untuk GET detail tiket ke server Jira tersebut. Kode yang dibaca tidak meneruskan seluruh judul jendela atau screenshot ke server lain. Halaman pengaturan Jira tidak menyediakan sakelar khusus untuk pemantau ini; sign-out memanggil Logout dan menghentikannya. Ini perilaku privasi yang patut diketahui, tetapi bukan bukti pengiriman konten layar secara tersembunyi.
- Perlindungan token yang baru disimpan pada kode bersama menggunakan Windows DPAPI dengan DataProtectionScope.CurrentUser; refresh token Box/Dropbox dan key uploader disimpan dengan mekanisme ini. Fungsi legacy masih menerima format enkripsi lama, tetapi bukan algoritme yang digunakan untuk nilai baru.
### Keamanan: callback OAuth Box/Dropbox menerima token tanpa memvalidasi pengirim atau state

- **Dampak yang mungkin:** bila request dari situs/proses lain berhasil mencapai listener lokal selama login Box atau Dropbox sedang berlangsung, request itu dapat mengirim JSON berisi `access_token` miliknya sendiri. Greenshot menerima nilai itu sebagai token login, lalu upload Box/Dropbox berikutnya dapat masuk ke akun milik pihak yang mengirim token, bukan akun pengguna. Ini berpotensi membocorkan screenshot yang hendak diunggah.
- **Penyebab:** `LocalJsonReceiver.ReceiveCodeAsync` membuka listener HTTP di `localhost` pada port acak dan menunggu maksimal empat menit. `ReceiveValuesAsync` menerima body JSON tanpa memeriksa `Origin`, metode HTTP, path, atau token korelasi yang kembali; respons juga mengizinkan `Access-Control-Allow-Origin: *`. `OAuth2Helper.AuthorizeViaDefaultBrowserAsync` lalu mengambil `access_token`/`refresh_token` dari hasil itu tanpa memverifikasi `state`. Nilai `state` yang diset receiver hanya nomor port, dan tidak dicocokkan kembali.
- **Kondisi eksploitasi:** listener tidak berjalan terus-menerus; celah ini hanya terbuka ketika alur otorisasi Box/Dropbox aktif (misalnya setup awal atau otorisasi ulang) dan pihak lain dapat menjangkau port localhost acak tersebut. Browser modern seperti Chrome meminta izin Local Network Access untuk akses situs publik ke localhost, sehingga permintaan situs berbahaya tidak otomatis berhasil tanpa melewati pembatasan/izin browser. Ini bukan bukti Greenshot rutin mengirim screenshot tanpa perintah pengguna.
- **Saran untuk pengguna:** tolak permintaan akses Local Network/localhost dari situs yang tidak dikenal. Untuk build yang tidak akan diperbarui, hindari menghubungkan Box/Dropbox bila tidak diperlukan. Perbaikan kode yang semestinya adalah validasi state acak yang rahasia dan sekali pakai, pemeriksaan origin/metode/content type, serta penolakan request yang bukan callback resmi.
- **Referensi:** [Chrome Local Network Access](https://developer.chrome.com/blog/local-network-access).

- RapidOCR hanya disertakan pada komponen `Full`/`Custom`, bukan `Default`. Unduhan model dan ONNX Runtime meminta pengguna menekan tombol Download; tombol Not now menolak unduhan. Bila jendela ditutup setelah unduhan dimulai, proses tetap berjalan dan Greenshot memberi notifikasi saat selesai. Model diproses lokal setelah diunduh; tidak ditemukan jalur pengiriman capture ke server OCR dari file yang dibaca.
- External Command hanya tersedia pada instalasi `Full`/`Custom`. Perintah baru dibuat pengguna sendiri atau diimpor; file perintah yang dibuat/diubah di luar Greenshot tidak digunakan sampai pengguna melihat nama program, argumen, dan detail input lalu menyetujuinya.
### Hal yang diperiksa dan tidak dinilai sebagai temuan

- Tidak ditemukan jalur pada file yang sudah dibaca yang mengirim screenshot diam-diam saat capture biasa.
- `ReadApplicationText` aktif secara default: untuk capture layar, Greenshot dapat membaca teks UI Automation yang terlihat agar seleksi/OCR lebih akurat. Kode yang dibaca membatasi hasil ke teks yang tampak di piksel, tidak membaca password fields atau bagian yang tertutup, dan tidak mencatat teks/tautan itu ke log. Pada jalur yang diperiksa, pembacaan ini lokal; metadata `Text` tetap tidak diekspor secara default. Ini bukan bukti upload diam-diam.
- Default metadata ekspor hanya `CaptureTime`. Field privat `Source` (judul jendela dan URL tab), `Text` (hasil OCR), dan `Barcodes` tidak ikut ditulis kecuali pengguna memilih field tersebut. Jika dipilih, file lokal dapat menyimpan data privat itu; ekspor ke tujuan non-file meminta persetujuan, sementara flow tanpa UI menghapus field privat.
- AI tools/MCP mati secara default dan meminta persetujuan program klien. Custom uploader hanya aktif untuk beta tester, file uploader luar harus diimpor/disetujui, server harus HTTPS (kecuali localhost), dan request memakai service tanpa redirect.
- Integrasi AI/MCP memerlukan `greenshot-mcp.exe` yang diunduh terpisah; installer normal tidak menyertakannya. Server MCP memakai transport `stdio` dan named pipe lokal, bukan listener jaringan. AI Tools harus diaktifkan dan tiap executable klien harus disetujui; setelah itu, recipe AI yang diaktifkan dapat mengirim hasil screenshot/jendela ke klien, termasuk isi jendela yang tertutup aplikasi lain. Ini bukan perilaku capture biasa, tetapi jangan setujui klien AI yang tidak dipercaya.
- Pemeriksaan update periodik adalah GET feed versi; tidak ditemukan mekanisme unduh/pasang update secara diam-diam pada `UpdateService`. Interval default 14 hari dan nilai 0 menonaktifkan pemeriksaan.
- Dialog crash report muncul secara lokal; tombol pencarian issue dan pelaporan GitHub memerlukan klik pengguna. Dari jalur dialog ini tidak terlihat pengiriman stack trace otomatis.
- Image search adalah fitur beta dan hanya berjalan pada export interaktif ketika pengguna memilih destination tersebut; penggunaan non-interaktif ditolak. Pertama kali, preview dan konfirmasi per engine ditampilkan; pengguna dapat mengingat persetujuan sehingga prompt tidak berulang, tetapi upload tetap memerlukan pemilihan destination. Bing memakai form lokal yang otomatis dikirim browser saat halaman dibuka; file HTML lokal dihapus dalam satu menit atau saat Greenshot keluar. Yandex menerima upload HTTPS langsung dan mengembalikan URL gambar publik.
- Browser extension Companion belum disertakan pada installer standar: `setup.iss` dan `setup-light.iss` sama-sama membiarkan include Native Messaging dalam keadaan komentar. Bila extension dipasang dan dihubungkan secara terpisah, izin `tabs` dan `<all_urls>` dipakai; `track_tab_urls` aktif secara default dan mengirim URL/judul tab aktif ke Greenshot lokal setiap perubahan tab. Kode extension yang dibaca tidak mengirimnya langsung ke server eksternal, dan pengaturan itu bisa dimatikan pada opsi extension. Dalam konfigurasi log rilis, level default `INFO`, sehingga log `DEBUG` dari tracker tidak dicatat.
- Email destination memakai MAPI dengan flag `MAPI_DIALOG`: saat dipilih ia membuka jendela compose email dan melampirkan file sementara; pengiriman email tetap ditangani dari aplikasi email, bukan dikirim otomatis oleh Greenshot.
- Outlook destination pada plugin Office menambahkan screenshot ke draft yang sedang dibuka atau membuat draft baru dan menampilkannya (`Display(false)`). Kode yang diperiksa tidak memanggil `Send`; pengiriman tetap menjadi tindakan pengguna di Outlook.
- Clipboard destination sengaja mengganti isi clipboard Windows ketika dipilih.
- Saat pengguna menjalankan capture dari clipboard yang hanya berisi HTML dengan tag `img` (tanpa format gambar/file langsung), `ClipboardService.GetImageAsync` mengunduh URL gambar yang tertulis di HTML. Server gambar tersebut menerima GET dari komputer pengguna (termasuk IP dan User-Agent Greenshot); URL tidak dibatasi ke domain tepercaya pada `ImageDownloader`. Ini hanya terjadi pada pemakaian capture clipboard, bukan upload screenshot saat idle. Hati-hati menyalin HTML dari sumber yang tidak dipercaya.
- Integrasi Imgur yang tersisa hanya untuk mengelola unggahan anonim dari versi lama. Build ini tidak melakukan upload screenshot baru ke Imgur; metadata/thumbnail unggahan lama diambil saat bagian Self-Service dibuka, penghapusan memerlukan konfirmasi, dan ekspor daftar tautan dilakukan dengan dialog penyimpanan.
- Katalog recipe memakai index bertanda tangan ECDSA P-256/SHA-256 dengan public key tertanam; setiap file recipe juga harus cocok dengan SHA-256 index. Instal/update tetap melewati validasi dan jendela approval pengguna; pemeriksaan katalog tidak memasang update otomatis.
- Plugin `External Command` hanya tersedia pada tipe instalasi `Full` atau `Custom`, bukan tipe `Default`. Include untuk `Custom Uploader` masih dikomentari pada daftar plugin installer, jadi uploader beta tersebut tidak ikut dikirim oleh installer ini.
- Pada tipe `Full`/`Custom`, definisi perintah eksternal dari folder `Commands` diperiksa melalui persetujuan startup; eksekusi command memakai `ProcessStartInfo` dengan `UseShellExecute=false` (tanpa shell). Fitur ini baru berdampak setelah pengguna memasang plugin dan memilih/menjalankan destination atau recipe terkait.

| `src/Greenshot.Base/Core/Export/DestinationExporter.cs` | `b7088feba02160066e881e575200ebc85a2234de` | 113 | 5808 | "" (baris terakhir kosong) |
| `src/Greenshot.Base/Core/Export/ExportResultHandler.cs` | `896acdac80a8858b694b32e37a2a94c1ad8d1b6d` | 112 | 4575 | "" (baris terakhir kosong) |
| `src/Greenshot.Base/Core/Export/PrivateMetadataRequest.cs` | `7290313b9c0ab877d4e39512c9b4dedbd312c0ab` | 125 | 5279 | "" (baris terakhir kosong) |
| `src/Greenshot.Base/Core/Export/SurfaceExportSource.cs` | `f384feadc69f11c1254a76e45efb966a1d16a9fd` | 322 | 13779 | "" (baris terakhir kosong) |
| `src/Greenshot.Plugin.CustomUploader/Destinations/CustomUploaderDestination.cs` | `ae9ecb6c4a87d99be2c019a812d288504821ca35` | 70 | 2847 | "" (baris terakhir kosong) |
| `src/Greenshot.Plugin.CustomUploader/Sxcu/UploaderRequest.cs` | `0f5ebe0a3932db2d35cbf3e06a5c4a75cc836a0f` | 116 | 5269 | "" (baris terakhir kosong) |
| `src/Greenshot.Plugin.CustomUploader/Sxcu/UploaderDefinition.cs` | `e682c183e57594ebe2dafde33396808c1d8ad112` | 75 | 3010 | "" (baris terakhir kosong) |
| `src/Greenshot.Plugin.CustomUploader/Sxcu/UploaderFile.cs` | `be7c334858f34c5528a524ba40ff6f8f2fa4595c` | 296 | 12205 | "" (baris terakhir kosong) |
| `src/Greenshot.Plugin.CustomUploader/CustomUploaderPlugin.cs` | `eabf82e475fca31137a716c9046f8a3e74cf7a98` | 286 | 13539 | "" (baris terakhir kosong) |
| `src/Greenshot.Plugin.CustomUploader/UploaderStore.cs` | `95da8bb94418026ac2f3f0fcdaca344741781a5f` | 345 | 12684 | "" (baris terakhir kosong) |
| `src/Greenshot.Base/Core/StringExtensions.cs` | `4d3388992e1cf16d394fc60ebb54e770544fedf7` | 182 | 8192 | `} ` (baris terakhir berisi kurung kurawal penutup) |
| `src/Greenshot.Base/Definitions/DefinitionApprovalAtStartup.cs` | `b7946194de06832673afccf04cc0b0e8d0b0f35f` | 91 | 4422 | "" (baris terakhir kosong) |
| `src/Greenshot.Base/Definitions/DefinitionImport.cs` | `1ea8f6989505d0d80988ca2fedb02b9162d5414d` | 125 | 5365 | "" (baris terakhir kosong) |
| `src/Greenshot.Base/Definitions/DefinitionFolder.cs` | `49ad4f2e6b2807a873034184310b2ce6b64d3707` | 383 | 13854 | "" (baris terakhir kosong) |
| `src/Greenshot.Base/Trust/FileApprovals.cs` | `54fcad822d253376865c8441b5b7882816cf1119` | 135 | 4760 | "" (baris terakhir kosong) |
| `src/Greenshot.Base/Trust/ProtectedRecordFile.cs` | `38011236cd2fa1574b54456e494ddcf8268e7e4a` | 127 | 5287 | "" (baris terakhir kosong) |
| `src/Greenshot/Ai/AiToolsIpcExtension.cs` | `9073ec1974c678d5495b5d3ad9dcabdaeacb6bc4` | 164 | 7282 | "" (baris terakhir kosong) |
| `src/Greenshot/Ai/AiToolAccess.cs` | `43d4ec0696d560c4837b2f622719474057452cf9` | 282 | 12730 | "" (baris terakhir kosong) |
| `src/Greenshot.Plugin.Dropbox/Destinations/DropboxDestination.cs` | `70088462545475a1074497335ffe628eee02f4c2` | 74 | 2895 | "" (baris terakhir kosong) |
| `src/Greenshot/SelfService/ViewModels/SystemInfoSectionViewModel.cs` | `a65d31ee793f2f53de1c9c037ea29070a7d22758` | 216 | 8898 | "" (baris terakhir kosong) |
| `src/Greenshot/ViewModels/BugReportViewModel.cs` | `0c5bc9edce381f19d0e4501747a3e396b3d4ac10` | 510 | 16980 | "" (baris terakhir kosong) |

| `src/Greenshot/Destinations/ImageSearch/ImageSearchDestination.cs` | `9d160838d81fe68e1f64bf79e44add76cd19c7a5` | 138 | 6096 | "" (baris terakhir kosong) |
| `src/Greenshot/Destinations/ImageSearch/ImageSearchEngine.cs` | `89dd08f1213751ac89cd02e93afedb6dc66934f6` | 192 | 8936 | "" (baris terakhir kosong) |
| `src/Greenshot/Destinations/FileDestination.cs` | `bedfd2e06eb9e08c6c8f5c3c9bb77153ffae2a11` | 550 | 28653 | "" (baris terakhir kosong) |
| `src/Greenshot/Destinations/FileWithDialogDestination.cs` | `18a92c7fafb8574064253c421f52bacda94f952f` | 50 | 2166 | "" (baris terakhir kosong) |
| `src/Greenshot.Base/Expressions/OutputTemplates.cs` | `ea2e87a3c6aad978b460f429806e12ce66d96373` | 204 | 9243 | "" (baris terakhir kosong) |
| `src/Greenshot.Base/Core/Enums/FileExistsAction.cs` | `a66c14a5d9b0512eaf35599b0dae2749825e3d31` | 43 | 1532 | "" (baris terakhir kosong) |

| `src/Greenshot/Ipc/IpcClientVerifier.cs` | `3bc6a7a9ff59bac965171680c88a4dba5b2c2bad` | 82 | 3946 | "" (baris terakhir kosong) |
| `src/Greenshot/Ipc/PipeClientProcess.cs` | `87d3b6a3ffe54474bcbe79f34f2edc8490349d4e` | 93 | 3601 | "" (baris terakhir kosong) |
| `src/Greenshot/Ipc/BrowserExtension/ExtensionOriginPolicy.cs` | `8fbeb9efd27f9b77f85ff97f570a3618cfca8446` | 164 | 6689 | "" (baris terakhir kosong) |
| `src/Greenshot/Ipc/BrowserExtension/BrowserExtensionIpcExtension.cs` | `4ba4c90dde61f62b90b3e0ce06685b77c00d56bd` | 221 | 8665 | "" (baris terakhir kosong) |
| `src/Greenshot.BrowserExtension/background.js` | `fe608d7c1edfb4700fc12ec59032f1195763259f` | 299 | 7672 | "" (baris terakhir kosong) |
| `src/Greenshot.BrowserExtension/manifest.json` | `34fdc7d7d780e5af9b13edb1228c0247a9902607` | 42 | 902 | "" (baris terakhir kosong) |
| `src/Greenshot.BrowserExtension/options/options.js` | `535cf426fb1d74a10fec06dfe5a3126eaab1d34f` | 38 | 1148 | "" (baris terakhir kosong) |
| `src/Greenshot.BrowserExtension/options/options.html` | `2e00b96a380499ee53dfb4ac3a12abece0d984f6` | 133 | 3082 | "" (baris terakhir kosong) |
| `src/Greenshot/Ipc/BrowserExtension/BrowserContextTracker.cs` | `e6e8cde9c815fdcb1f526af165e45952f50f990d` | 159 | 5583 | "" (baris terakhir kosong) |
| `src/Greenshot/log4net-release.xml` | `17f1beb4fa6e2f6fdba0435e0051adcba03d63fa` | 28 | 1036 | `</configuration>` |

| `src/Greenshot/Ipc/NamedPipeServer.cs` | `ac348ff24ca73d4815819ff1b1cd18ee0b2f8a9b` | 514 | 23981 | "" (baris terakhir kosong) |
| `src/Greenshot/Ipc/NamedPipeEndpoint.cs` | `174a9fc33e89a731829270c1ba83629e2fd8881b` | 82 | 3049 | "" (baris terakhir kosong) |
| `src/Greenshot/Helpers/GreenshotCommandLine.cs` | `c4b065047fd02098fd6a1d9b21bc4c70bd4601a5` | 292 | 13620 | "" (baris terakhir kosong) |
| `src/greenshot-proxy/main_proxy.c` | `29f381efb58b62addf3c41de5df825c1ba6784c9` | 89 | 2934 | "" (baris terakhir kosong) |
| `src/greenshot-proxy/extension_relay.c` | `d1c37450302f597455faea2ebba506cf03d6e9d4` | 82 | 2541 | "" (baris terakhir kosong) |
| `src/greenshot-proxy/protocol.c` | `8375f1e109d755996d65511bf7b385f105ea897e` | 125 | 3683 | "" (baris terakhir kosong) |
| `src/greenshot-proxy/pipe_utils.c` | `7ee25e63153fd3ddce7343c005579da383aebdc7` | 205 | 5770 | "" (baris terakhir kosong) |
| `src/greenshot-proxy/framing.c` | `4fc4b9c11a856106ed4ed1dfb350ffe3f46b9616` | 159 | 4363 | "" (baris terakhir kosong) |
| `src/greenshot-proxy/rt.c` | `2ee2cf6ee3189acd8994916ccdb7c671102b7fed` | 319 | 8593 | "" (baris terakhir kosong) |
| `src/greenshot-proxy/main_cli.c` | `78a46e6576789d9301bdd54f7ffc98e80a768736` | 120 | 4949 | "" (baris terakhir kosong) |
| `src/greenshot-proxy/common.h` | `daefd684f77354dc620f1b8c57feed3c36e23380` | 35 | 1536 | "" (baris terakhir kosong) |
| `src/greenshot-proxy/framing.h` | `12130bc2c488b9c4f7d544c8ccc95bb540b38ff0` | 25 | 1067 | "" (baris terakhir kosong) |
| `src/greenshot-proxy/extension_relay.h` | `1d683959b13db7653a46b99c17af5acac8be0248` | 13 | 601 | "" (baris terakhir kosong) |
| `src/greenshot-proxy/protocol.h` | `ac023e8c41d858db7f04477a22a8b2edba7a3714` | 51 | 2049 | "" (baris terakhir kosong) |
| `src/greenshot-proxy/pipe_utils.h` | `6c666c2c03640123f42d7531e75bdedc4ffd6ce1` | 20 | 775 | "" (baris terakhir kosong) |
| `src/greenshot-proxy/rt.h` | `73d5fca9022ffbd3c044f2932f6a2fc54eda2267` | 43 | 1778 | "" (baris terakhir kosong) |
| `src/greenshot-proxy/crt_helpers.c` | `f3f609df51ef59468ec999ddab19fe4833d90188` | 49 | 1447 | "" (baris terakhir kosong) |

| `src/Greenshot-Installer/setup.iss` | `0370b9a675b336085f4d2577f15fb8a5742a792f` | 17 | 579 | "" (baris terakhir kosong) |
| `src/Greenshot-Installer/includes/setup-header.iss` | `dd981852bf5dedc51b87ea0fa465cf55c9a6c685` | 64 | 2814 | "" (baris terakhir kosong) |
| `src/Greenshot-Installer/includes/cleanup.iss` | `cfdcacb5a028822bff8ea93ef6b636aeeb70535e` | 107 | 6637 | "" (baris terakhir kosong) |
| `src/Greenshot-Installer/includes/code.iss` | `46aa5924cf4666cb99852d160135046f4f9105a6` | 404 | 15695 | "" (baris terakhir kosong) |
| `src/Greenshot-Installer/additional_files/autostart.inf` | `f3be263ac716acd171fb8a2d00092c5906798090` | 12 | 608 | "" (baris terakhir kosong) |
| `src/Greenshot-Installer/includes/url-protocol.iss` | `7a6b28a2de487fc4177cc854924b627dee090278` | 12 | 1150 | "" (baris terakhir kosong) |
| `src/Greenshot-Installer/includes/core-files.iss` | `5e64dcea53c65476530cba7d1e8701db51aa5b66` | 78 | 8252 | "" (baris terakhir kosong) |
| `src/Greenshot-Installer/setup-light.iss` | `7833afe6f1af5df3e5661773c49426e5763a0464` | 18 | 829 | "" (baris terakhir kosong) |
| `src/Greenshot-Installer/includes/types.iss` | `d1f5209de4eb7e3c8f24470657946edc34834dc2` | 6 | 224 | "" (baris terakhir kosong) |
| `src/Greenshot-Installer/includes/defines.iss` | `5e31bb0084c76bceb646c788c3eb37a5111edbbc` | 25 | 911 | "" (baris terakhir kosong) |

| `prepare-portable.ps1` | `76db29234eb58f1f2d5412268dc968394fc0b587` | 86 | 3821 | "" (baris terakhir kosong) |
| `build-and-deploy.ps1` | `cc80aa736fded5144e953b45550671d4358e573c` | 177 | 6118 | "" (baris terakhir kosong) |
| `src/Greenshot/Helpers/StartupHelper.cs` | `b373f0c5bc6c8b98fcfa60ac3ebd91b649876dfe` | 344 | 13788 | "" (baris terakhir kosong) |
| `src/Greenshot/Helpers/ApplicationStartupHelper.cs` | `93645133056ddd823c6ccac1ba0f064d1e64b6d4` | 127 | 5600 | "" (baris terakhir kosong) |
| `src/Greenshot/Helpers/CaptureHelper.cs` | `a9b935d706485956466681a246ea8213edf58054` | 106 | 4676 | "" (baris terakhir kosong) |
| `src/Greenshot.Base/Core/Capture.cs` | `dd8b5764e74a58831a34ae3f17e85821c9cf3339` | 441 | 14425 | `} ` (baris terakhir `}`) |
| `src/Greenshot.Base/Core/CaptureDetails.cs` | `7dd20e84ffab7675f06cf394b40d55b8e4d54940` | 237 | 7541 | `} ` (baris terakhir `}`) |

| `src/Greenshot.Base/Capturing/ScreenCapture.cs` | `3800b37c3aa9a0490141891823b90478dbe9571c` | 245 | 11872 | "" (baris terakhir kosong) |
| `src/Greenshot/Recipes/Pipeline/CapturePipeline.cs` | `78aaaf5b9d5aa5fde048839d8fd9652da6bac567` | 263 | 13664 | "" (baris terakhir kosong) |
| `src/Greenshot/Recipes/Pipeline/DestinationDispatcher.cs` | `95396f4e566d866f69528f643b96fa06bc802333` | 303 | 17249 | "" (baris terakhir kosong) |
| `src/Greenshot/Recipes/Pipeline/CaptureFlowRunner.cs` | `b7f8a14de472c504d1ea201dd5437c7a7e057198` | 246 | 11167 | "" (baris terakhir kosong) |
| `src/Greenshot.Base/Capturing/GdiCaptureBackend.cs` | `b9c96e84e4e37b822147cf0aafa2a6075ccc0aad` | 279 | 13557 | "" (baris terakhir kosong) |
| `src/Greenshot.Base/Capturing/GraphicsCaptureBackend.cs` | `024340baea5d15dc7c5eab56c9790ea6c49f4ebe` | 80 | 3466 | "" (baris terakhir kosong) |
| `src/Greenshot/Capturing/CaptureDeviceCaptureSource.cs` | `0ab9548083ab4d58f4193d60e8aaf7583e82f08b` | 246 | 10807 | "" (baris terakhir kosong) |
| `src/Greenshot.Base/Core/ClipboardService.cs` | `e7b53f7b05179f3e1e9ba317380ca5dea459092a` | 152 | 7029 | "" (baris terakhir kosong) |
| `src/Greenshot.Base/Core/WindowCapture.cs` | `bee56253cf08382e1f20c323a91f60c1b70564db` | 214 | 10810 | "" (baris terakhir kosong) |
| `src/Greenshot.Base/Capturing/WindowCaptureSession.cs` | `01e74a554c2bd9669b6a4592cef77bb63077f49d` | 203 | 8184 | "" (baris terakhir kosong) |
| `src/Greenshot.Base/Capturing/WindowCaptureTool.cs` | `90bc289d5dfe5ec816c817f71bb64d139cfa4e01` | 459 | 19085 | "" (baris terakhir kosong) |
| `src/Greenshot.Base/Capturing/LiveCaptureSource.cs` | `21263b886d3bb132a8334c4b0d67057e2ebe54a6` | 481 | 19641 | "" (baris terakhir kosong) |

| `docs/vNext/autostart.md` | `0c292fea7cad74bcd8554dcb9042a7534afecdee` | 277 | 16941 | "" (baris terakhir kosong) |
| `src/Greenshot/Plugins/PluginHelper.cs` | `67d1b994ff755c3dd1a3191ad78833e0313a4ebe` | 512 | 23020 | "" (baris terakhir kosong) |

| `docs/vNext/plugin-loading.md` | `515792768bac57c2a5e37b6b66d342f8a59f47e0` | 99 | 6493 | "" (baris terakhir kosong) |

| `docs/vNext/plugins-and-destinations.md` | `fccc505caf367104afae581dd77d6295d94d1e5c` | 89 | 6799 | "" (baris terakhir kosong) |
| `docs/vNext/image-search.md` | `d74fa983c92f3e19c101bb00723a597cd1893979` | 29 | 1920 | "" (baris terakhir kosong) |

## Pembacaan penuh tambahan pada snapshot ad9e641368fe6577d3453669fce6d773ca2c9b42

Sebelas file berikut diambil utuh dengan satu `fetch_file` per file, SHA blob cocok dengan Git tree, dan seluruh isi berhasil dikeluarkan ke konteks. Tidak satu pun dari file tambahan ini menghasilkan temuan baru yang memenuhi ambang dampak nyata untuk pemakaian harian.

| File | Blob SHA | Baris | Karakter | Kutipan baris terakhir |
|---|---|---:|---:|---|
| `src/Greenshot/Configuration/EditionDefaults.cs` | `12dea2fdb5fcaa99a1adfc3357998f762822a64e` | 62 | 2478 | "" (baris terakhir kosong) |
| `src/Greenshot/Destinations/DestinationWindowDestination.cs` | `e1d330a6ab650f10301cb133e0c3a93d9ee518bb` | 117 | 5593 | "" (baris terakhir kosong) |
| `src/Greenshot/Destinations/PickerDestination.cs` | `c3487f089a9ebcd055dab7510a15a3c891cec0ba` | 70 | 3054 | "" (baris terakhir kosong) |
| `src/Greenshot/Destinations/Win10OcrDestination.cs` | `0d057f13472109fab48ce69ebc539b8198afb396` | 68 | 2953 | "" (baris terakhir kosong) |
| `src/Greenshot/Destinations/Win10ShareDestination.cs` | `a6a55e60de0b79f3fe936f679f2380a1fbeae421` | 117 | 4602 | "" (baris terakhir kosong) |
| `src/Greenshot/Views/ShareHostWindow.cs` | `1481a5216d43e9919efacfc9d15c94372e7a6903` | 323 | 12776 | "" (baris terakhir kosong) |
| `src/Greenshot.Base/Core/ImageIO.cs` | `a485d5c725fbfb72caa43089ffc407e5c51d0f40` | 784 | 33549 | `}` |
| `src/Greenshot.Plugin.RapidOcr/Files/RemoteZip.cs` | `04d213444927c1421b75031aae52a71b8e5aebe0` | 162 | 8233 | "" (baris terakhir kosong) |
| `src/Greenshot.Plugin.RapidOcr/Files/RapidOcrFiles.cs` | `9f638e7e3dcd9ab1fa8c07a96b7895b09e506df6` | 290 | 12047 | "" (baris terakhir kosong) |
| `src/Greenshot.Plugin.RapidOcr/RapidOcrEngine.cs` | `0c74b9708ab9a7644d9c86c2d60a1f01ee67efe8` | 295 | 11777 | "" (baris terakhir kosong) |
| `src/Greenshot.Plugin.RapidOcr/RapidOcrPlugin.cs` | `08e120df31991c0c1d6451b3f628349102e86605` | 85 | 3161 | "" (baris terakhir kosong) |

Catatan tambahan:
- `ImageIO.cs` mengatur file sementara Greenshot di `%TEMP%\Greenshot\Files`; file terdaftar dibersihkan oleh housekeeping setelah 10 jam atau saat keluar, sementara file yang masih digunakan dibiarkan sampai bisa dihapus. Ini bukan jalur upload eksternal.
- RapidOCR tidak mengunduh model atau ONNX Runtime sebelum pengguna menyetujui dialog unduhan. Setiap file diperiksa ukuran dan SHA-256 yang ditanam dalam kode sebelum dipindahkan ke nama final dan dipakai. Pemrosesan OCR pada engine ini berjalan lokal.
- Windows Share membuat PNG sementara lalu menyerahkannya ke dialog Share Windows; pemilihan aplikasi penerima dilakukan lewat dialog sistem, bukan upload tersembunyi oleh Greenshot.

## Pembacaan penuh tambahan pada snapshot ff9a7264aa17a4246b7ccec92ba67f6650b87548

Dua puluh enam file tambahan di bawah diambil menggunakan satu `fetch_file` tanpa rentang baris per file. Untuk masing-masing, blob SHA hasil fetch cocok dengan entri Git tree pada snapshot ini; seluruh isi dikeluarkan ke konteks secara utuh. Untuk output yang melampaui batas tampilan, isi yang sama diambil ulang lalu dikeluarkan dalam chunk karakter berurutan tanpa celah dari awal sampai akhir. Tiga file lain yang dibaca ulang (`src/Greenshot.Base/Core/CoreConfigurationImpl.cs`, `src/Greenshot/Recipes/Pipeline/DestinationDispatcher.cs`, dan `src/Greenshot/Destinations/FileDestination.cs`) sudah tercatat pada checklist sebelumnya dan tidak diduplikasi pada tabel ini.

| File | Blob SHA | Baris | Karakter | Kutipan baris terakhir |
|---|---|---:|---:|---|
| `src/Greenshot/Settings/ViewModels/SettingsViewModel.cs` | `1f6203443e9a0be166cc2f6e1f02f90fe872bd34` | 583 | 22711 | "" (baris terakhir kosong) |
| `src/Greenshot/Settings/Views/SettingsWindow.xaml.cs` | `6ce000f6815f23721195b600928461fcbf28c445` | 671 | 27292 | "" (baris terakhir kosong) |
| `src/Greenshot/Settings/ViewModels/SettingsViewModel.Plugins.cs` | `94b2986afa7285829904416577de1d315cac0877` | 246 | 11596 | "" (baris terakhir kosong) |
| `src/Greenshot/Settings/ViewModels/SettingsViewModel.AiTools.cs` | `f5e600e2d55be0c8b6d9671c046a6ffba1fd6d65` | 221 | 9333 | "" (baris terakhir kosong) |
| `src/Greenshot/Settings/ViewModels/SettingsViewModel.Updates.cs` | `4ef7a31d2776ea200faaf4c5d83cbfa09529736a` | 173 | 5998 | "" (baris terakhir kosong) |
| `src/Greenshot/Settings/ViewModels/SettingsViewModel.ExportMetadata.cs` | `5a8a412b0a96f8be82462e9a2a68834d4bf78365` | 111 | 4363 | "" (baris terakhir kosong) |
| `src/Greenshot/Notifications/NotificationCaptures.cs` | `9aa1b578c894cc0b894d36e6b87e707f0755a87e` | 315 | 13539 | "" (baris terakhir kosong) |
| `src/Greenshot/Recipes/Steps/DestinationExportStep.cs` | `e49d019973735055bb08ab1b5e72c93134a3b880` | 519 | 32270 | "" (baris terakhir kosong) |
| `src/Greenshot/Recipes/Triggers/TriggerManager.cs` | `31e91778102ccc50c7131c551f40af76263aef68` | 391 | 17593 | "" (baris terakhir kosong) |
| `src/Greenshot/Recipes/BuiltInExtensions.cs` | `d9e55723f76eab385d1dfe89b06ca951edf5ac0e` | 213 | 9841 | "" (baris terakhir kosong) |
| `src/Greenshot/Recipes/TrayClickRecipes.cs` | `5662b17189ed87b520b8f26975c030b23069d48f` | 149 | 6303 | "" (baris terakhir kosong) |
| `src/Greenshot/Notifications/NotificationRecipes.cs` | `ee3a12266683f468a58ca3e9b62276561914abf2` | 56 | 2364 | "" (baris terakhir kosong) |
| `src/Greenshot/Ai/AiToolRecipes.cs` | `4b6326d52b488ed47f323374990122468e19ffcc` | 143 | 6856 | "" (baris terakhir kosong) |
| `src/Greenshot.BrowserExtension/popup/popup.css` | `245c87c0afb4fef08b54139de19151e71cb46753` | 166 | 2445 | "" (baris terakhir kosong) |
| `src/Greenshot.BrowserExtension/popup/popup.html` | `f638bcd86115e90a5f92a8540d8a6aba45da1f8f` | 40 | 1187 | "" (baris terakhir kosong) |
| `src/Greenshot.BrowserExtension/popup/popup.js` | `112fdf6ec9521bde3d79c84d05705cc5efa01584` | 92 | 3397 | "" (baris terakhir kosong) |
| `src/Greenshot/Recipes/Steps/SourceAcquisitionStep.cs` | `7ec0a0c040a37688d4c68948f38bdcf7547635e8` | 634 | 34130 | "" (baris terakhir kosong) |
| `src/Greenshot.Base/Capturing/ApplicationText.cs` | `f0b7290e4faca2107e31cacb39c117924889e6e9` | 292 | 14024 | "" (baris terakhir kosong) |
| `src/Greenshot/Native/OcrEngineSelector.cs` | `318c504bdc3f2e194bfc25ad5dc9dd46307e0519` | 241 | 10021 | "" (baris terakhir kosong) |
| `src/Greenshot/Native/Win10OcrProvider.cs` | `8fc60c86abac8dc2f8fd070d7c8c201663625159` | 424 | 19673 | "" (baris terakhir kosong) |
| `src/Greenshot/Recipes/Steps/OcrStep.cs` | `3b1b6dcd031994af443adb62aa210dbbeb14a85f` | 132 | 5801 | "" (baris terakhir kosong) |
| `src/Greenshot/Recipes/Triggers/ClipboardTrigger.cs` | `ac1f59613ecab2d770e43a019899554264e4a5ac` | 208 | 8845 | "" (baris terakhir kosong) |
| `src/Greenshot/Recipes/Views/RecipeApprovalWindow.xaml.cs` | `7275ca6d958ee3d60c69c461be906cec7e9f2b8a` | 1241 | 57293 | "" (baris terakhir kosong) |
| `src/Greenshot/Recipes/Approval/RecipeEditApproval.cs` | `4738d6390e05f2ac4ce7a05affe3848a184c223d` | 181 | 8084 | "" (baris terakhir kosong) |
| `src/Greenshot/Recipes/Steps/DynamicDestinationStep.cs` | `b9a146656575006e89657ca77b174ca441a64a72` | 150 | 7046 | "" (baris terakhir kosong) |
| `src/Greenshot/Recipes/Steps/UserPromptStep.cs` | `e96bf4a49eb11dc2a7fd6f6eb6f3792aefbc4317` | 150 | 6956 | "" (baris terakhir kosong) |
## Pembacaan penuh tambahan kedua pada snapshot ff9a7264aa17a4246b7ccec92ba67f6650b87548

Enam file berikut diambil utuh dengan satu `fetch_file` tanpa rentang baris per file. Masing-masing blob SHA cocok dengan Git tree. Isi setiap file dikeluarkan ke konteks secara utuh; bila output terpotong, sisa isi dikeluarkan melalui chunk karakter berurutan tanpa celah.

| File | Blob SHA | Baris | Karakter | Kutipan baris terakhir |
|---|---|---:|---:|---|
| `src/Greenshot/Ai/AiRecipeIpcHandler.cs` | `a6d065559885dff1c88eb9c3fec60dea2bf46aeb` | 835 | 40716 | "" (baris terakhir kosong) |
| `src/Greenshot.Base/Recipes/RecipeValidator.cs` | `db30f25e1f04ca37e214044b3c00bddc560bf952` | 1388 | 70864 | "" (baris terakhir kosong) |
| `src/Greenshot/Recipes/Pipeline/DagExecutionEngine.cs` | `3da436d1365c25c29553582e0ae2c12e95705801` | 869 | 41282 | "" (baris terakhir kosong) |
| `src/Greenshot/Recipes/RecipeDescriber.cs` | `1b8837b8dd1e5e151252734b6025240e429c4de1` | 607 | 26738 | "" (baris terakhir kosong) |
| `src/Greenshot/Recipes/RecipeManager.ExtensionFiles.cs` | `3c8d083e096a388836d457fc70425a91a883741a` | 424 | 19557 | "" (baris terakhir kosong) |
| `src/Greenshot.Base/Recipes/Pipeline/IRequiresExternalCommandAuthorization.cs` | `f6d3106b9379603f8535e3785280b8848a2623c1` | 108 | 3858 | "" (baris terakhir kosong) |

Catatan hasil pemeriksaan:
- Proposal recipe dari AI memerlukan klien yang sudah diizinkan, validasi recipe, dan persetujuan melalui dialog. Trigger proposal AI dimulai dalam keadaan nonaktif; extension otomatis juga tetap nonaktif sampai pengguna mengaktifkannya.
- Validator memeriksa parameter/kontrak, referensi option, transisi flow, serta menolak siklus. Ia juga membatasi recipe extension agar tidak mengambil capture sendiri atau memakai destination sebelum tahap AfterExport.
- Mesin DAG melewati destination yang dinonaktifkan/diblokir dan memberi konteks/payload terpisah pada cabang paralel yang independen.
- Uraian persetujuan dibentuk dari definisi recipe, termasuk langkah upload/perintah/file-system serta risiko trigger clipboard, schedule, command line, file-open, browser, dan AI.
- Extension recipe yang berubah tidak dipercaya hanya karena nama/path sama: loader memvalidasi isi dan mencocokkan hash SHA-256 serta gate izin; file yang berubah dilepas sampai disetujui lagi.
## Pembacaan penuh tambahan ketiga pada snapshot ff9a7264aa17a4246b7ccec92ba67f6650b87548

File ini diambil utuh menggunakan satu `fetch_file` tanpa rentang baris. Blob SHA hasil fetch cocok dengan entri Git tree. Seluruh isi dikeluarkan dalam potongan karakter berurutan dari awal sampai karakter terakhir.

| File | Blob SHA | Baris | Karakter | Kutipan baris terakhir |
|---|---|---:|---:|---|
| `src/Greenshot/Recipes/Views/DynamicDestinationWindow.xaml.cs` | `a37146c3f03222a1e78d52d80f7370b2b3f42bb8` | 703 | 29302 | "" (baris terakhir kosong) |

Catatan: jendela tujuan ekspor menampilkan destination yang tersedia dan menutup tanpa pilihan bila waktu habis. Dalam kondisi itu `SelectedDestination` tetap `null`; tidak ada destination fallback yang dijalankan.

## Pembacaan penuh tambahan keempat pada snapshot f6d340bee74e69998a9e2f62a971671ad6b9bef3

Tiga file berikut belum tercatat selesai pada audit sebelumnya. Masing-masing diambil melalui satu fetch_file tanpa rentang baris, SHA hasil fetch cocok dengan blob Git tree, dan isi keseluruhan dikeluarkan ke konteks tanpa bagian terlewat.

| File | Blob SHA | Baris | Karakter | Kutipan baris terakhir |
|---|---|---:|---:|---|
| `src/Greenshot.Plugin.CustomUploader/Recipes/CustomUploaderStep.cs` | `3dbc4d74b614c674780a0c2ae70fd3eb9597a11f` | 149 | 7012 | "" (baris terakhir kosong) |
| `src/Greenshot.Plugin.CustomUploader/Views/CustomUploaderSettingsView.xaml.cs` | `c9d2c842d4521c57727a025b8121fba75ff995a8` | 202 | 8994 | "" (baris terakhir kosong) |
| `src/Greenshot.Plugin.CustomUploader/ViewModels/CustomUploaderSettingsViewModel.cs` | `500cbfb44dfc2b6fd71add2be793d2776bab6c1a` | 478 | 18511 | "" (baris terakhir kosong) |

Catatan hasil pemeriksaan:
- Halaman pengaturan Custom Uploader mengimpor file secara manual, meminta pengguna melihat server tujuan dan konfirmasi, dan meminta konfirmasi lagi untuk uploader yang ditambahkan/diubah di luar Greenshot. Penghapusan uploader dan pelupaan riwayat upload juga dilakukan lewat UI.
- Upload capture tidak dipicu oleh halaman pengaturan; jalur eksekusi terdapat pada recipe step/destination dan harus mengikuti otorisasi recipe. Untuk uploader tanpa tautan hapus, proses import menawarkan pengingat dengan preview sebelum setiap upload, tetapi pengguna dapat memilih import tanpa pengingat.


## Pembacaan penuh tambahan kelima pada snapshot c27cd22c24d98b3c3af926b147eafc8c36539ab2

Sepuluh file berikut diambil masing-masing melalui satu fetch_file tanpa rentang baris. SHA hasil fetch cocok dengan blob Git tree dan isi keseluruhan dikeluarkan ke konteks.

| File | Blob SHA | Baris | Karakter | Kutipan baris terakhir |
|---|---|---:|---:|---|
| `src/Greenshot.Plugin.Dropbox/Api/DropboxUtils.cs` | `3bd6f471c6ee65b3bbe24be60aa65c64e9767b4b` | 112 | 5348 | "" (baris terakhir kosong) |
| `src/Greenshot.Plugin.Dropbox/DropboxPlugin.cs` | `3510f6517017ce601aae16bd82efa3c5ff873250` | 101 | 4247 | "" (baris terakhir kosong) |
| `src/Greenshot.Plugin.Box/BoxPlugin.cs` | `ffbb3bc998db763f325d1b0729fda8be3b92869c` | 109 | 4345 | "" (baris terakhir kosong) |
| `src/Greenshot.Plugin.Box/Api/BoxUtils.cs` | `1c5a72198af4eb5912bb1b25e08513ed4f989869` | 141 | 6534 | `}` |
| `src/Greenshot.Plugin.Box/BoxConfigurationImpl.cs` | `47643c60e15d744d5c06fca66b1e955543762aef` | 47 | 2002 | "" (baris terakhir kosong) |
| `src/Greenshot.Plugin.Box/IBoxConfiguration.cs` | `06ac5eb41f01ce12613d5f513f1ab19959ff93dc` | 69 | 2699 | "" (baris terakhir kosong) |
| `src/Greenshot.Plugin.Box/Destinations/BoxDestination.cs` | `e620a53f9d5c753a50ad6b8a897fd6fb7ebfa92f` | 65 | 2579 | "" (baris terakhir kosong) |
| `src/Greenshot.Plugin.Box/Views/BoxConfigurationView.xaml` | `afc1c3ac70961cc6bd07e66e9552461c2f7603dd` | 33 | 1534 | "" (baris terakhir kosong) |
| `src/Greenshot.Plugin.Box/Views/BoxConfigurationView.xaml.cs` | `fb2bd20c99ef5ff471f1110af3deb225606162e4` | 42 | 1579 | "" (baris terakhir kosong) |
| `src/Greenshot.Plugin.Box/Recipes/BoxStep.cs` | `224b2f80c3a2c02bcd075623505cf35189b12365` | 122 | 5633 | "" (baris terakhir kosong) |

Catatan hasil pemeriksaan:
- Dropbox dan Box menyediakan destination serta recipe step. Upload capture dilakukan melalui alur export/recipe, bukan sebagai operasi tersembunyi saat Greenshot idle. Kedua integrasi menggunakan OAuth untuk mengotorisasi akun layanan.
- Recipe step Box mewajibkan otorisasi akses jaringan. Box destination juga merupakan pilihan ekspor tersendiri.
- Pengaturan Box yang terlihat di UI tidak menampilkan properti UseSharedLink. Temuan privasi terkait default shared link dicatat pada bagian temuan berdampak pada pengguna harian.


## Pembacaan penuh tambahan keenam pada snapshot 94dfd37e4f50b40cd7b345c1d95c3f60fb48c658

Sembilan belas file berikut diambil masing-masing melalui satu fetch_file tanpa rentang baris. SHA hasil fetch cocok dengan SHA blob pada Git tree 9e82c6d2e76b6f9490b41e3fca674e4c61083032, dan isi masing-masing file dikeluarkan lengkap ke konteks tanpa bagian terlewat.

| File | Blob SHA | Baris | Karakter | Kutipan baris terakhir |
|---|---|---:|---:|---|
| `src/Greenshot.Plugin.Atlassian/AtlassianPlugin.cs` | `d946c52bae777be4789ff67ae5167183b41f6a47` | 134 | 5737 | "" (baris terakhir kosong) |
| `src/Greenshot.Plugin.Atlassian/Confluence/Destinations/ConfluenceDestination.cs` | `677fd8e20062c4a859fc27d0605db0c209fa56e1` | 334 | 12423 | "" (baris terakhir kosong) |
| `src/Greenshot.Plugin.Atlassian/Confluence/Api/ConfluenceClient.cs` | `5c59096070b179f3c8cd9a198bf9d3b2acdce4d6` | 256 | 12058 | "" (baris terakhir kosong) |
| `src/Greenshot.Plugin.Atlassian/Jira/Destinations/JiraDestination.cs` | `f27afbe097acc16b4bdd0acce70d2d7c009b180c` | 257 | 10730 | "" (baris terakhir kosong) |
| `src/Greenshot.Plugin.Atlassian/Jira/Api/JiraConnector.cs` | `b118b23a7fdb9c4d59da947117c7cbecc5fb344a` | 426 | 15133 | "" (baris terakhir kosong) |
| `src/Greenshot.Plugin.Atlassian/Jira/Api/JiraClient.cs` | `ffa81d068de85b22dd013a0f0c9458936a6e849e` | 242 | 11713 | "" (baris terakhir kosong) |
| `src/Greenshot.Plugin.Atlassian/Jira/Recipes/JiraStep.cs` | `3f0a49c293f1b51afac0f6284aa88994f3b3d4dc` | 151 | 7942 | "" (baris terakhir kosong) |
| `src/Greenshot.Plugin.Atlassian/Jira/Monitoring/JiraMonitor.cs` | `8d6e0be32e1d994f6bd755424f651d3f9c6ea0f1` | 254 | 9401 | `}` |
| `src/Greenshot.Plugin.Atlassian/AtlassianSignIn.cs` | `37b809f3b279370e954250029fc8dc1812787892` | 43 | 1818 | "" (baris terakhir kosong) |
| `src/Greenshot.Plugin.Atlassian/Confluence/Api/Confluence.cs` | `d9e05f73fffe36b1867efe10c9cabf62b022575b` | 220 | 8737 | "" (baris terakhir kosong) |
| `src/Greenshot.Plugin.Dropbox/Recipes/DropboxStep.cs` | `34bfae9c6d83d4e402461a7b7c18296905e7add1` | 121 | 5501 | "" (baris terakhir kosong) |
| `src/Greenshot.Plugin.Dropbox/DropboxConfigurationImpl.cs` | `c141a02cd873cf44f6e044a6e682808605dc749a` | 47 | 2014 | "" (baris terakhir kosong) |
| `src/Greenshot.Plugin.Dropbox/IDropboxConfiguration.cs` | `f5377020bab8692ff6c557a58c18582bf58b8665` | 61 | 2415 | "" (baris terakhir kosong) |
| `src/Greenshot.Plugin.Atlassian/Jira/IJiraConfiguration.cs` | `dae5c9ee13f64477123cfd6e395b90cea7e07230` | 57 | 2040 | "" (baris terakhir kosong) |
| `src/Greenshot.Plugin.Atlassian/Jira/Views/JiraConfigurationView.xaml` | `77e8a53e4969bc840f9c2b05d1e3c69efd290c3f` | 42 | 2031 | "" (baris terakhir kosong) |
| `src/Greenshot.Plugin.Atlassian/Jira/Views/JiraConfigurationView.xaml.cs` | `62aa68d98ff4bf37a0b608dc0e5225749ae2a1b2` | 69 | 2542 | "" (baris terakhir kosong) |
| `src/Greenshot.Plugin.Atlassian/Views/AtlassianConfigurationView.xaml` | `e4d880bcbffd5ddf38edefbf46801ae46e84c68f` | 14 | 977 | "" (baris terakhir kosong) |
| `src/Greenshot.Plugin.Atlassian/Views/AtlassianConfigurationView.xaml.cs` | `fa7f2b1b78bc596729cbb30b4f9938cf31e18e0b` | 40 | 1552 | "" (baris terakhir kosong) |
| `src/Greenshot.Plugin.Atlassian/Views/AtlassianSettingsViewModel.cs` | `e2080130fb13034681393214fcbd0a438ccde51e` | 42 | 1483 | "" (baris terakhir kosong) |

Catatan hasil pemeriksaan:
- Atlassian/Jira/Confluence dan Dropbox melakukan upload hanya melalui destination atau recipe yang dipilih. Recipe step yang dibaca mengimplementasikan otorisasi jaringan. Jira destination menampilkan dialog pemilihan issue bila belum ditentukan; Confluence menampilkan dialog pemilihan halaman dan nama file.
- Pemantau Jira dipasang setelah login; ringkasan perilaku dan cakupan datanya dicatat di bagian Hal yang diperiksa. Tidak ditemukan jalur yang mengirim capture secara otomatis dari monitor tersebut.


## Pembacaan penuh tambahan ketujuh pada snapshot b71ebe70b18b6164e7c8cbf883edd9c02b410c4f

Dua puluh file berikut diambil masing-masing melalui satu fetch_file tanpa rentang baris. SHA hasil fetch cocok dengan blob SHA Git tree 6aa5865ac620da250afdff67af49a34e7c2deb67. Seluruh isi setiap file dikeluarkan lengkap ke konteks.

| File | Blob SHA | Baris | Karakter | Kutipan baris terakhir |
|---|---|---:|---:|---|
| `src/Greenshot.Plugin.Atlassian/Confluence/Recipes/ConfluenceStep.cs` | `e98cb709bf32edde1c3caced2804c70635218b73` | 146 | 7613 | "" (baris terakhir kosong) |
| `src/Greenshot.Plugin.Atlassian/Confluence/IConfluenceConfiguration.cs` | `6c666fb04a163ee5a07ead7eee29e62a7ce9ebd8` | 74 | 2838 | "" (baris terakhir kosong) |
| `src/Greenshot.Plugin.Atlassian/Confluence/Views/ConfluenceConfigurationView.xaml` | `ac524a83eccde65c65896ea37648c0e00e2a0b1b` | 56 | 2845 | "" (baris terakhir kosong) |
| `src/Greenshot.Plugin.Atlassian/Confluence/Views/ConfluenceConfigurationView.xaml.cs` | `bd4675be38130a68c9722133dc1a371f58d0dd44` | 67 | 2495 | "" (baris terakhir kosong) |
| `src/Greenshot.Plugin.Atlassian/Confluence/Views/ConfluenceUploadWindow.xaml` | `3072433daf727627483eb3f11ec6fb05bfc40f23` | 39 | 1995 | "" (baris terakhir kosong) |
| `src/Greenshot.Plugin.Atlassian/Confluence/Views/ConfluenceUploadWindow.xaml.cs` | `249a873d2e594f8da0b931a9dde87ea6d8b006f2` | 97 | 3169 | `}` |
| `src/Greenshot.Plugin.Atlassian/Confluence/Views/ConfluenceSearchPage.xaml.cs` | `941fdcecdfc521c45db741755c41e78bdec6c0f0` | 131 | 4484 | `}` |
| `src/Greenshot.Plugin.Atlassian/Confluence/Views/ConfluenceTreePickerPage.xaml.cs` | `4ea1660d3f27c2e8bb897723b8a2f7ed9ca1decc` | 195 | 7244 | "" (baris terakhir kosong) |
| `src/Greenshot.Plugin.Atlassian/Confluence/Views/ConfluenceAttachmentExistsWindow.xaml.cs` | `93ac4ac7932a725bb7dec89af29c81fc4d495751` | 80 | 2931 | "" (baris terakhir kosong) |
| `src/Greenshot.Plugin.Atlassian/Jira/Views/JiraUploadWindow.xaml.cs` | `5508c11dc7bb7949a22bf0ded8b0253b713d6039` | 413 | 12742 | "" (baris terakhir kosong) |
| `src/Greenshot.Plugin.Atlassian/Jira/Views/JiraUploadWindow.xaml` | `7b32db044b03ca1d20f8c6cb0a58db3c2544185a` | 95 | 5874 | "" (baris terakhir kosong) |
| `src/Greenshot.Plugin.Atlassian/Confluence/Views/ConfluenceAttachmentExistsWindow.xaml` | `23e25a6ab7cfe6cc24acedad906ddc0deee883cd` | 43 | 2636 | "" (baris terakhir kosong) |
| `src/Greenshot.Plugin.Atlassian/Confluence/Views/ConfluenceSearchPage.xaml` | `961046cf4f4608f5f4393a1cb352c3eec0ef4661` | 50 | 2701 | "" (baris terakhir kosong) |
| `src/Greenshot.Plugin.Atlassian/Confluence/Views/ConfluenceTreePickerPage.xaml` | `b7391ead046ef2857fa7c79331fe0e42ae28e655` | 22 | 1253 | `</Page>` |
| `src/Greenshot.Plugin.Atlassian/Confluence/Api/ConfluenceEntities.cs` | `42a296383c2674eae076556bab3b2eb26e5f186f` | 132 | 3723 | "" (baris terakhir kosong) |
| `src/Greenshot.Plugin.Atlassian/Confluence/Api/Entities/Page.cs` | `87654eea7c9bafb6feae312e664ee2784dec7477` | 43 | 1409 | "" (baris terakhir kosong) |
| `src/Greenshot.Plugin.Atlassian/Confluence/Api/Entities/Space.cs` | `b156cb372b26d38bd73b1a854b69c7ce95d1f18d` | 47 | 1564 | "" (baris terakhir kosong) |
| `src/Greenshot.Base/Core/OAuth/OAuth2AuthorizeMode.cs` | `f1b034c92635d6f90df74e9ad898734687959756` | 33 | 1413 | `}` |
| `src/Greenshot.Base/Http/ServerSignInOptions.cs` | `fde17c71f1c905ce95852f784aff8b68f2b773f6` | 50 | 1930 | "" (baris terakhir kosong) |
| `src/Greenshot.Base/Wpf/ViewModels/ServerSignInViewModel.cs` | `3928a36b2931692bb74f9bc1fd13e6d0d36bcac9` | 251 | 8559 | "" (baris terakhir kosong) |

Catatan hasil pemeriksaan:
- Layar Confluence meminta pemilihan halaman dan nama file, dan hanya mengirim setelah tombol Upload. Bila attachment bernama sama, dialog meminta pengguna memilih versi baru atau nama berbeda.
- Jira meminta pengguna memilih issue, dapat menambahkan komentar dan nama file, lalu hanya mengunggah setelah pengguna menekan Upload. Pemantau judul jendela sebelumnya dijelaskan pada catatan Atlassian.
- OAuth untuk Box/Dropbox menggunakan LocalJsonReceiver; kekurangan validasi callback dicatat pada temuan keamanan di atas. Token refresh yang disimpan berada dalam konfigurasi terenkripsi; access token dan expiry ditetapkan runtime-only pada konfigurasi plugin.


## Pembacaan penuh tambahan kedelapan pada snapshot kode b71ebe70b18b6164e7c8cbf883edd9c02b410c4f

Dua belas file berikut diambil masing-masing melalui satu fetch_file tanpa rentang baris. SHA hasil fetch cocok dengan blob SHA Git tree 6aa5865ac620da250afdff67af49a34e7c2deb67, dan isi keseluruhan tiap file dikeluarkan ke konteks. DropboxDestination.cs juga dibaca ulang secara penuh dengan SHA yang cocok, tetapi sudah tercentang dan memiliki baris verifikasi pada tabel sebelumnya sehingga tidak diduplikasi di sini.

| File | Blob SHA | Baris | Karakter | Kutipan baris terakhir |
|---|---|---:|---:|---|
| `src/Greenshot.Plugin.Dropbox/Views/DropboxConfigurationView.xaml` | `eae9dc85241602f567e7258ee736efbb21c6825a` | 33 | 1550 | "" (baris terakhir kosong) |
| `src/Greenshot.Plugin.Dropbox/Views/DropboxConfigurationView.xaml.cs` | `d6c9f8c1441ec540026b693b55afde5ee0896bac` | 42 | 1595 | "" (baris terakhir kosong) |
| `src/Greenshot.Plugin.Box/Api/BoxEntities.cs` | `9e701a98eaa3a0447a68188bf5e7d09a523a049f` | 55 | 2015 | `}` |
| `src/Greenshot.Plugin.Box/Greenshot.Plugin.Box.Credentials.template` | `a6983aeabde11afaae83eb2a3acd1d356b0b8d09` | 32 | 1290 | "" (baris terakhir kosong) |
| `src/Greenshot.Plugin.Dropbox/Greenshot.Plugin.Dropbox.Credentials.template` | `5520b1d0bb18f724db6a56ac1d6db2b7fae65480` | 32 | 1316 | "" (baris terakhir kosong) |
| `installer/validate-installation.ps1` | `cf9db3beef693f04c8b4d345ca2f913747d9ba1a` | 21 | 816 | "" (baris terakhir kosong) |
| `chocolatey/tools/chocolateyBeforeModify.ps1` | `e982a4f6536bc657a34982c8cbe788c016c1104d` | 1 | 75 | `﻿Get-Process Greenshot* | Stop-Process -Force -ErrorAction SilentlyContinue` |
| `chocolatey/tools/chocolateyInstall.ps1.template` | `0e95111375bb3d8be3b21e1463f87daec90a79a4` | 18 | 543 | "" (baris terakhir kosong) |
| `chocolatey/tools/chocolateyuninstall.ps1` | `b67c0175b84699b5d4b50d34c9081961e92f3177` | 12 | 498 | `}` |
| `chocolatey/greenshot.nuspec.template` | `050b28965f430eac9984dbf8c02a011e5a94316a` | 34 | 1898 | "" (baris terakhir kosong) |
| `installer/appinfo.ini.template` | `f72728addacef095cf125c821593f40c518513be` | 37 | 586 | "" (baris terakhir kosong) |
| `installer/portable/Other/Source/PortableApps.comInstallerCustom.nsh` | `25dbbad438f293071619ea21e694748f844f6c5b` | 5 | 274 | `!macroend` |

Catatan hasil pemeriksaan:
- Destination Dropbox hanya melakukan upload ketika dipilih pengguna; recipe step terkait memerlukan izin jaringan. Pengaturan plugin hanya menampilkan format upload dan opsi menyalin tautan ke clipboard.
- Template kredensial Box/Dropbox berisi placeholder Client ID/Secret untuk proses build, bukan token atau password pengguna.
- Skrip Chocolatey menggunakan checksum paket saat instalasi; sebelum modifikasi hanya menghentikan proses Greenshot, dan uninstall memanggil uninstaller di lokasi Program Files.
- PortableApps post-install membuka halaman thank-you melalui URL HTTP dan menyertakan versi paket dalam query string. Tidak ada konten screenshot atau kredensial pada URL tersebut; perilaku ini bukan temuan berdampak besar bagi pengguna harian.


## Pembacaan penuh tambahan kesembilan pada snapshot kode 95d150702118544c8eb8388f909b16a87e28ce49

Tiga puluh sembilan file berikut diambil masing-masing melalui satu fetch_file tanpa rentang baris. SHA hasil fetch cocok dengan blob SHA Git tree d41925c0245629ccf5f4984b7d74009016fbfcb0. Seluruh isi masing-masing file dikeluarkan lengkap ke konteks.

| File | Blob SHA | Baris | Karakter | Kutipan baris terakhir |
|---|---|---:|---:|---|
| `src/Greenshot/Ipc/BrowserExtension/BrowserExtensionRecipes.cs` | `20c933019d9db0f160a1dbe79a56484946425bb0` | 55 | 2332 | "" (baris terakhir kosong) |
| `src/Greenshot/Ipc/BrowserExtension/ImportCaptureDecoder.cs` | `cdef061490f77f442dd9c7e3496fdcdf6519132d` | 146 | 5658 | "" (baris terakhir kosong) |
| `src/Greenshot.Plugin.ExternalCommand/Greenshot.Plugin.ExternalCommand.csproj` | `ea76f161c3fb674945414ddc7eecfe1632cb196d` | 27 | 949 | "" (baris terakhir kosong) |
| `src/Greenshot.Plugin.ExternalCommand/IExternalCommandConfiguration.cs` | `0d570a4f1705db071a0d8ed2f8cf36bd80273d83` | 115 | 5011 | "" (baris terakhir kosong) |
| `src/Greenshot.Plugin.ExternalCommand/ViewModels/AppPickerViewModel.cs` | `385b82c6162b8833b77fd1974002c9265233b8d8` | 155 | 4943 | "" (baris terakhir kosong) |
| `src/Greenshot.Plugin.ExternalCommand/ViewModels/CommandSettingsViewModel.cs` | `87426948a85620453c7a00a33027869e1e26c351` | 367 | 14749 | "" (baris terakhir kosong) |
| `src/Greenshot.Plugin.ExternalCommand/ViewModels/CommandEditorViewModel.cs` | `3eb81a5474b36eda5ed4c6316e9552f0053d9432` | 320 | 12089 | "" (baris terakhir kosong) |
| `src/Greenshot.Plugin.ExternalCommand/Views/CommandSettingsView.xaml.cs` | `52aaeefff9256388bea191261403cb0089fd7fd9` | 187 | 6853 | "" (baris terakhir kosong) |
| `src/Greenshot.Plugin.ExternalCommand/Views/CommandEditorWindow.xaml.cs` | `7c9fcafc5d4608ecd34f17b0534f543aac669b03` | 79 | 3209 | "" (baris terakhir kosong) |
| `src/Greenshot.Plugin.ExternalCommand/Views/AppPickerWindow.xaml.cs` | `dea534f3f4e42ae227053266ed97a2657cdae718` | 111 | 4107 | "" (baris terakhir kosong) |
| `src/Greenshot.Plugin.ExternalCommand/Views/CommandSettingsView.xaml` | `cf61aea388c440a9d631976ecbc9d04ace94f73b` | 50 | 3747 | "" (baris terakhir kosong) |
| `src/Greenshot.Plugin.ExternalCommand/IconCache.cs` | `78f24b0ee1f7f983cee6777da1835f075a17a1a2` | 100 | 3771 | "" (baris terakhir kosong) |
| `src/Greenshot.Plugin.ExternalCommand/Views/AppPickerWindow.xaml` | `bf9b94a9c4e0fe86c785e15611bca87b3ae2ae23` | 60 | 4244 | "" (baris terakhir kosong) |
| `src/Greenshot.Plugin.ExternalCommand/Views/CommandEditorWindow.xaml` | `ebe07b7b5235da205efc15888da82e4965eaa737` | 135 | 12183 | "" (baris terakhir kosong) |
| `src/Greenshot-Installer/additional_files/org.greenshot.proxy.json` | `a01a583dc48c7ca31c8a0feb0205f6cb8c8e9cc3` | 10 | 227 | "" (baris terakhir kosong) |
| `src/Greenshot-Installer/additional_files/org.greenshot.proxy-firefox.json` | `24b90a95bb04c7653edced3aefe26bfe75ac721b` | 10 | 204 | "" (baris terakhir kosong) |
| `src/Greenshot-Installer/includes/browser-extension.iss` | `59eedb17f366af4e1c903ede8dcb53b51e38d234` | 16 | 1403 | "" (baris terakhir kosong) |
| `src/Greenshot-Installer/scripts/prune-plugin-files.ps1` | `752d15910cbc1b2c1d55f3ced34557f691fd31bf` | 54 | 1811 | "" (baris terakhir kosong) |
| `src/Greenshot/Helpers/Entities/UpdateFeed.cs` | `b4980e53b12693d9c05062ef8ab4992234f82ef3` | 38 | 1511 | `}` |
| `src/Greenshot-Installer/scripts/check-core-files.ps1` | `1446dc73317fb8dec2b0a4fd8d9ccfb17ae13b51` | 66 | 3126 | "" (baris terakhir kosong) |
| `src/Greenshot-Installer/scripts/generate-checksums.ps1` | `7a445a980b48c87649bb488c4b1574be50ee5d0e` | 64 | 2507 | "" (baris terakhir kosong) |
| `src/Greenshot-Installer/scripts/generate-sboms.ps1` | `4defe9dc11624adb8aa56363d2f0ed3af1a8e35c` | 77 | 3001 | "" (baris terakhir kosong) |
| `src/Greenshot-Installer/includes/plugins/atlassian.iss` | `27927a62c798288911a220b797b816542c4de350` | 14 | 776 | "" (baris terakhir kosong) |
| `src/Greenshot-Installer/includes/plugins/box.iss` | `d395a45a12a9884c8585e00fef4923b0fd6020c8` | 15 | 655 | "" (baris terakhir kosong) |
| `src/Greenshot-Installer/includes/plugins/dropbox.iss` | `96f25ced12820fa05c5731a242ff0cc8543cf9f4` | 15 | 727 | "" (baris terakhir kosong) |
| `src/Greenshot-Installer/includes/plugins/greenboard.iss` | `f6c0897bf608f43afa4edf6242516ee5026bd7aa` | 12 | 690 | "" (baris terakhir kosong) |
| `src/Greenshot-Installer/includes/plugins/office.iss` | `a4c45bdf8454c3c9d39f598a5156bf6705029136` | 22 | 1018 | "" (baris terakhir kosong) |
| `src/Greenshot-Installer/includes/plugins/pdf.iss` | `ee58b6c53ca4a2f35d01d0df1a1668f034808f69` | 13 | 641 | "" (baris terakhir kosong) |
| `src/Greenshot-Installer/includes/plugins/stamps.iss` | `5d8bbbd33ab9710ab95cb17b3b53b9c633039ae2` | 12 | 642 | "" (baris terakhir kosong) |
| `src/Greenshot-Installer/includes/plugins/zxing.iss` | `d82547e2a2b5f5a591385599acf40334b5ba5d8d` | 27 | 1181 | "" (baris terakhir kosong) |
| `src/Greenshot-Installer/includes/plugins/collage.iss` | `cb3df1de49c76ce8c6ca3b2e5e5e9f6214a183fe` | 32 | 3141 | "" (baris terakhir kosong) |
| `src/Greenshot-Installer/includes/plugins/rapidocr.iss` | `5c33a56607313df21c98181187ef40c079fa4466` | 33 | 2456 | "" (baris terakhir kosong) |
| `src/Greenshot-Installer/includes/plugins/recipeeditor.iss` | `0bb6eaa07451954ad3e58000725292b4d0768b30` | 14 | 791 | "" (baris terakhir kosong) |
| `src/Greenshot-Installer/includes/languages.iss` | `c7dab74a5da019dc642b8def9ab3d900afbe245b` | 195 | 13390 | "" (baris terakhir kosong) |
| `src/Greenshot.Plugin.RapidOcr/ViewModels/RapidOcrDownloadViewModel.cs` | `d6ee716285a2e69e657e1be8a8ce027be30ad05c` | 263 | 9333 | "" (baris terakhir kosong) |
| `src/Greenshot.Plugin.RapidOcr/IRapidOcrConfiguration.cs` | `f5b7f3ad8dcac147a18e2000881438e568345004` | 52 | 2132 | "" (baris terakhir kosong) |
| `src/Greenshot.Plugin.RapidOcr/Views/RapidOcrDownloadWindow.xaml.cs` | `0787b3bddeef31b983d6bb7e5ace350bf4b523f5` | 93 | 3402 | "" (baris terakhir kosong) |
| `src/Greenshot.Plugin.RapidOcr/Views/RapidOcrConfigurationView.xaml.cs` | `51013b111e626fd4078df01b65ea3478bf754eae` | 39 | 1638 | "" (baris terakhir kosong) |
| `src/Greenshot.Plugin.RapidOcr/Views/RapidOcrDownloadWindow.xaml` | `e68cb413b652e2bda9a4cad7b850b25c9e35599c` | 85 | 5745 | "" (baris terakhir kosong) |

Catatan hasil pemeriksaan:
- Include Native Messaging dan registrasi browser hanya diaktifkan bila baris include khusus dibuka saat build installer; pada installer Full dan Light saat ini, include itu masih berupa komentar.
- Pemeriksaan plugin installer menunjukkan Box, Dropbox, Atlassian, RapidOCR, dan beberapa plugin beta ditujukan untuk tipe Full/Custom; Office, PDF, Recipe Editor, dan ZXing masuk tipe Default juga.
- Skrip pemeriksaan core files, checksum, SBOM, dan pruning hanya menyiapkan daftar serta validasi paket build; tidak ada pengumpulan data pengguna di skrip yang dibaca.

## File yang belum dapat dicentang

- `AUDIT.md`: versi sebelum pembaruan pertama pada sesi ini (SHA `8e78d6e46c3ab48276e0914750a2801754f195e0`) telah dibaca penuh: 3.311 baris dan 236.340 karakter. Versi yang lebih baru ditulis oleh audit ini tetapi tidak dibaca ulang penuh sampai karakter terakhir; karena itu checklist `AUDIT.md` tetap `[ ]`.
- Seluruh file lain yang masih `[ ]` pada tree belum boleh dianggap telah dibaca atau aman.
