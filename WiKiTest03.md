```java
    /**
     * 标题上完成按钮点击
     *
     * @param inputText 输入的文本
     * @param type      类型
     */
    public void onTitleActionClick(String inputText, ImSettingView.Type type) {
        if (TextUtils.isEmpty(inputText)) {
            switch (type) {
                case EDIT_ROOM_NAME:
                    mModel.toastHintText(R.string.im_not_allow_group_name_empty);
                    break;
                case EDIT_NICK_NAME:
                    mModel.toastHintText(R.string.im_not_allow_nick_name_empty);
                    break;
                default:
                    break;
            }
        } else {
            if (inputText.length() >= 20) {
                //TODO
                switch (type) {
                    case EDIT_ROOM_NAME:
                        mModel.toastHintText(R.string.im_room_name_to_long);  //mModel.toastHintText(R.string.im_room_name_to_long)
                        break;
                    case EDIT_NICK_NAME:
                        mModel.toastHintText(R.string.im_nick_name_to_long);
                        break;
                    default:
                        break;
                }
                return;
            }
            if (GeneralUtil.isNetworkConnectToast(mActivity)) {
                if (mImAction != null) {
                    switch (type) {
                        case EDIT_ROOM_NAME:
                            mImAction.changeRoomName(mRoomId, inputText);
                            break;
                        case EDIT_NICK_NAME:
                            mImAction.setAliasName(mRoomId, inputText);
                            break;
                        default:
                            break;
                    }
                }
            }
        }
    }
```