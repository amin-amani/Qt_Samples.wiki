### Qt 5.14 silent install
first of all create qt.qs file with below content:
```

function Controller() {
    installer.autoRejectMessageBoxes();
    installer.installationFinished.connect(function() {
        gui.clickButton(buttons.NextButton);
    })
}

Controller.prototype.WelcomePageCallback = function() {
    // click delay here because the next button is initially disabled for ~1 second
    gui.clickButton(buttons.NextButton, 10000);
}

Controller.prototype.CredentialsPageCallback = function() {
    gui.clickButton(buttons.NextButton);
}
Controller.prototype.ObligationsPageCallback = function() {
    var page = gui.pageWidgetByObjectName("ObligationsPage");
    page.obligationsAgreement.setChecked(true);
    page.completeChanged();
    gui.clickButton(buttons.NextButton);
}
Controller.prototype.IntroductionPageCallback = function() {
    gui.clickButton(buttons.NextButton);
}

Controller.prototype.TargetDirectoryPageCallback = function()
{
    gui.currentPageWidget().TargetDirectoryLineEdit.setText(installer.value("HomeDir") + "/Qt5.14.1");
    gui.clickButton(buttons.NextButton);
}

Controller.prototype.ComponentSelectionPageCallback = function() {
    var widget = gui.currentPageWidget();

      widget.selectAll();
	widget.deselectComponent("qt.qt5.5141.android");
	widget.deselectComponent("qt.qt5.5141.src");
	widget.deselectComponent("qt.qt5.5141.qtwebengine");
	widget.deselectComponent("qt.qt5.5141.webgl");
    //widget.deselectAll();
    //widget.selectComponent("qt.qt5.5141.gcc_64");
    //widget.selectComponent("qt.qt5.5141.qtquickcontrols");

    // widget.deselectComponent("qt.tools.qtcreator");
    // widget.deselectComponent("qt.514.qt3d");
    // widget.deselectComponent("qt.514.qtcanvas3d");
    // widget.deselectComponent("qt.514.qtlocation");
    // widget.deselectComponent("qt.514.qtquick1");
    // widget.deselectComponent("qt.514.qtscript");
    // widget.deselectComponent("qt.514.qtwebengine");
    // widget.deselectComponent("qt.extras");
    // widget.deselectComponent("qt.tools.doc");
    // widget.deselectComponent("qt.tools.examples");

    gui.clickButton(buttons.NextButton);
}

Controller.prototype.LicenseAgreementPageCallback = function() {
    gui.currentPageWidget().AcceptLicenseRadioButton.setChecked(true);
    gui.clickButton(buttons.NextButton);
}

Controller.prototype.StartMenuDirectoryPageCallback = function() {
    gui.clickButton(buttons.NextButton);
}

Controller.prototype.ReadyForInstallationPageCallback = function()
{
    gui.clickButton(buttons.NextButton);
}

Controller.prototype.FinishedPageCallback = function() {
var checkBoxForm = gui.currentPageWidget().LaunchQtCreatorCheckBoxForm;
if (checkBoxForm && checkBoxForm.launchQtCreatorCheckBox) {
    checkBoxForm.launchQtCreatorCheckBox.checked = false;
}
    gui.clickButton(buttons.FinishButton);
}
```
if you have qt installed on your system you can find qtaccount.ini from /home/"user"/.local/share/Qt
 
copy qtaccount.ini to /root/.local/share/Qt

install qt using this command:
```
./qt-opensource-linux-x64-5.14.1.run --script qt.qs --verbose -platform minimal
```