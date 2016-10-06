## 1. Preparation
Install PHP 5.4 or later: [http://php.net/manual/en/install.php](http://php.net/manual/en/install.php) For better encryption performance, install the [libsodium PHP extension](https://paragonie.com/book/pecl-libsodium/read/00-intro.md#installing-libsodium). This step is optional; if the libsodium PHP extension is not available, the SDK will automatically fall back to (slower) pure PHP code for ECC encryption. A 64bit version of PHP is required for pure PHP encryption.

To install the libsodium PHP extension:

```shell
pecl install libsodium
```

Then add the following line to your php.ini file:

```ini
extension=libsodium.so
```

## 2. Download the PHP API Tool
Get the [**latest release from GitHub**](https://github.com/rugk/threema-msgapi-sdk-php/releases) or download the official version from [the homepage](https://gateway.threema.ch/en/developer/sdk-php).

Alternatively use git to clone the last development version of the repo:

```shell
git clone https://github.com/rugk/threema-msgapi-sdk-php.git
```

You can also use Composer if you want to include this library into yours. To do so [please install Composer](https://getcomposer.org/doc/00-intro.md#installation-linux-unix-osx) and [include the library as a required library](https://getcomposer.org/doc/01-basic-usage.md). This library is called [`rugk/threema-msgapi-sdk-php`](https://packagist.org/packages/rugk/threema-msgapi-sdk-php).

## 3. Unzip the file
If you have downloaded the files from GitHub or the website you have to unzip them. To do so please follow these instructions. Replace `x.x.x` with the version number you downloaded.

On **Mac/Linux**, run the following command in a terminal window:

```shell
unzip threema-msgapi-sdk-php-x.x.x.zip
```

_or_<br>On **Windows**, right-click on the downloaded file (**threema-msgapi-sdk-php-x.x.x.zip**) file and select "Extract All...". A dialog box opens; enter a location and click on "Extract".

You may also [install Libsodium](https://paragonie.com/book/pecl-libsodium/read/00-intro.md#installing-libsodium) before continuing as it is more secure than the PHP implementation of the NaCl, which is used when Libsodium is not available.

## 4. Generate a keypair by running the tool
Open a shell (on Windows open the command line) and go to the directory where you have extracted the ZIP. Create a new private and public key by typing the following command:

```shell
php threema-msgapi-tool.php -g privateKey.txt  publicKey.txt
```

A new key pair will be generated. The private key will be saved in `privateKey.txt` and the public key in `publicKey.txt`. Both keys are formatted in hexadecimal with a prefix that indicates the key type.

**IMPORTANT:** Create a backup (or preferably multiple backups) of your private key! If you lose it, your custom Threema ID will be unusable. Threema has no way to recover lost private keys for you, and it is also not possible to assign a new key to an existing ID.<br>You should also keep the `privateKey.txt` file in a directory where it is accessible for the PHP-SDK, but not for visitors of the website. More information and important security tips can be found in [our Security guide](https://github.com/rugk/threema-msgapi-sdk-php/wiki/Security-guide).

## 5. Request custom Threema ID and submit key
Log in to your profile on the Threema Gateway website, click on "ID" in the navigation bar and then "Request Threema ID".<br>Choose End-to-End mode, enter the desired ID, and copy & paste the public key from the `publicKey.txt` file.

## 6. Wait for review
Wait until your custom Threema ID has been reviewed and accepted. As this is a manual process, it may take several days.

When your ID has been accepted, you will receive an API secret for authentication with the service.

## 7. Send a message
For the example below, let's say you want to send a message to the ID `ECHOECHO`\*. Your custom ID is `*MYAPIID` and the API secret is `df4oUM7eYei3kEAV`.

Before you can encrypt and send your message, you need to retrieve the recipient's public key. Type the following command to do that:

```shell
php threema-msgapi-tool.php -l -k ECHOECHO "*MYAPIID" df4oUM7eYei3kEAV
```

The tool will print the public key of the ID ECHOECHO:

```
public:4a6a1b34dcef15d43cb74de2fd36091be99fbbaf126d099d47d83d919712c72b
```

You can store this public key so you don't have to look it up every time you want to send a message, and you can also verify it independently by comparing it with the contents of the recipient's public QR code. Now encrypt and send your message by typing the following command:

```shell
echo "This is my message." | php threema-msgapi-tool.php -S ECHOECHO "*MYAPIID" df4oUM7eYei3kEAV privateKey.txt "public:4a6a1b34dcef15d43cb74de2fd36091be99fbbaf126d099d47d83d919712c72b"
```

Your private key will be read from the file that you generated earlier on. The public key of the recipient can be passed directly on the command line.

*Please note: the `ECHOECHO` ID does not return messages from API IDs, so you will not get anything back.

_Note:_ Originally copied with permission from [the official hompage](https://gateway.threema.ch/en/developer/howto/create-keys/php).
