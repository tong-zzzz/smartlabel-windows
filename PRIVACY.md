SmartLabel 2.3.0 and 2.2.2  |  Privacy and local storage

The app converts PDF labels locally. It has no account, analytics or upload
service. It reads PDFs you add and checks files in the selected output folder
for the saved-label list and optional cleanup. Names, addresses and barcodes
remain visible on labels. Windows receives the label and document name when
you print. Cloud sync and network printers follow your own settings.

Community displays a dismissible local promotion for SmartLabel Pro. This
build does not fetch ads, track views or clicks, or send order data to
advertisers. In 2.2.2, the optional checkout link goes to Gumroad
(https://gumroad.com/privacy). Existing receipt activation remains available.
In portable 2.3.0, the optional link opens the Microsoft Store listing. The
Store edition starting at 2.3.0 asks Microsoft for the signed-in Store
account's app and Pro entitlement at startup, hourly, on restore and after
purchase. Microsoft handles Store checkout (https://privacy.microsoft.com/).
SmartLabel does not receive card details or send label contents for licensing.
Pro hides the bar.

Starting in 2.3.0, Community keeps local dates and sheet counts only in
%LOCALAPPDATA%\SmartLabel\print-counts.sqlite3. These counts are separate
from order history; clearing it does not reset the allowance. Counts are
not uploaded. The daily allowance renews at local midnight.
The Microsoft Store package uses Store updates, not the local updater.
Windows may redirect app data paths and remove private app data when
uninstalling the Store package. Keep backups of files you want to retain.

License & updates uses a random ID, not hardware serial numbers. The ID,
optional signed Pro license, update folder preference and verified local
versions are stored under %LOCALAPPDATA%\SmartLabel. No update
server is contacted. Only manual offline issuance needs an installation ID to issue a
license. History CSV exports contain order details: store them securely.
Clearing history does not remove exported files or activation information.
Community shows 3 days, Pro shows 30. Both retain up to 30 days locally.

Activating a Gumroad purchase sends the license key and product ID over
HTTPS to api.gumroad.com (which also sees your IP address and app version).
No PDFs, order data or installation ID are included. SmartLabel discards
the purchase details. Windows protects the local gumroad.dpapi cache under
your user account. After activation SmartLabel rechecks when due at startup
and hourly while open, skipping checks for 24 hours after success. Offline
use of Pro lasts 30 days from the last successful check. Removing activation
deletes the local credential but does not release the Gumroad usage count.
Offline .smartlicense files remain supported without online verification.

Pro dispatch packs are opt-in exports. Their grouped PDFs and optional
single-label archives contain shipping addresses. Filenames can contain order
or tracking IDs. Checklist.html includes order details and source filenames,
including excluded entries. These exports are NOT automatically recycled:
keep them private and remove them when no longer needed.

Watch folder is off by default. If enabled, the folder path is saved with
preferences. While open, SmartLabel examines new PDFs directly in that folder,
prepares recognized labels and queues them for review. Choose a dedicated
folder. The app does not print automatically or remove incoming documents.

History is on by default from version 1.8. The local, unencrypted index at
%LOCALAPPDATA%\SmartLabel\orders.sqlite3 stores activity times, source names,
output paths, file hashes, printer and page details, and recognized carrier,
recipient name, tracking and order IDs. No page images are kept in this index.
Records over 30 days old expire on access or idle maintenance. Turn recording
off or clear existing entries in History. Neither action removes PDFs, duplicate
warnings or pending recovery. Loading a page from a multi-page record saves a
single-page copy in your output folder. Records can outlive the underlying PDF.

Saved templates in %APPDATA%\SmartLabel\crop-templates.json contain the chosen
name, sheet dimensions, crop coordinates and rotation, not PDF pages. Avoid
customer details in names. Merged PDFs contain all included labels and may
be eligible for the same cleanup as other outputs in the active save folder.

Preferences are in %APPDATA%\SmartLabel\settings.json. The local print log in
%LOCALAPPDATA%\SmartLabel\logs uses hashed document names, page and queue
numbers, device dimensions, timings and error types. It rotates at about 1 MB
with up to three backups. It does not record PDF contents or full paths.

The desktop app uses %LOCALAPPDATA%\SmartLabel\print-state.json to detect
duplicates and resume one interrupted batch. It stores timestamps and hashes
of page pixels and supported barcode values, not page images or decoded
tracking text. History older than 30 days expires at the next locked journal
operation. Until you finish or discard a batch, its record also contains PDF
paths, printer name, hashes and per-page states. These paths may include names.
Pending batch PDFs are protected from automatic cleanup. Closing or uninstalling
the portable version does not clear this local record. On a shared PC use separate Windows accounts.

Automatic cleanup starts enabled. It checks the current output directory at
startup and hourly while open. Recognized local outputs more than 14 days old
can move to the Windows Recycle Bin. Disable the checkbox if you want to keep
them. Closing the app stops cleanup. Removing the portable app does not erase settings,
logs, original PDFs or outputs. Review these folders on shared computers.

Never send support a real shipping label. Reproduce issues using the included
sample or obscure names, addresses, order numbers, tracking numbers, barcodes
and QR codes first.
