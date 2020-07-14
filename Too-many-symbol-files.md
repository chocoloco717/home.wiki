1. 이것 먼저 적용해 보았음.(해결 안됨)
"debug information format" in configuration and change it from DWARF with dSYM File to DWARF only.

2. post_install do |installer|
    installer.pods_project.targets.each do |target|
        target.build_configurations.each do |config|
            config.build_settings['DEBUG_INFORMATION_FORMAT'] = 'dwarf'
        end
    end
end

3. <key>UIRequiredDeviceCapabilities</key>
<array>
    <string>arm64</string>
</array>


=> 계속 warning 나오면 다른 것도 순차적으로 시도할 예정.

참고 https://stackoverflow.com/questions/25755240/too-many-symbol-files-after-successfully-submitting-my-apps