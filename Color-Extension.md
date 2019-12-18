extension UIColor {
    static func rgb(_ red: CGFloat, green: CGFloat, blue: CGFloat) -> UIColor {
        return UIColor(red: red/255, green: green/255, blue: blue/255, alpha: 1)
    }
    
    static func rgba(_ red: CGFloat, green: CGFloat, blue: CGFloat, alpha: CGFloat) -> UIColor {
        return UIColor(red: red/255, green: green/255, blue: blue/255, alpha: alpha)
    }
}


struct CustomColors {
    
    static let mainBG = UIColor.rgb(239, green: 242, blue: 251) // EFF2FB // #eff2fb
    static let highlightBG = UIColor.rgb(227, green: 231, blue: 234)  // E3E7EA  // hovar
}