# 컴포넌트 구조 설계

> https://www.figma.com/file/q6PM19inLAgy5wtybv6Zk8/Untitled?type=whiteboard&node-id=0-1&t=o0Ir89dEDbEsg4hS-0

# 코딩 컨벤션
1. event handler function naming: `on` `COMPONENT` `EVENT` ex. onDropdownClick
2. Props: 
- 1개일 때 onDropdownClick={onDropdownClick}
- 2개 이상일 땐 ... spread로 ex. `{...{onDropdownClick, dropdownList}}`
3. [Styled Component Transient props](https://styled-components.com/docs/api#transient-props)
4. theme에서 사용하는 property 명시 ex. ${({ theme: { opacity } }) => opacity.hover};