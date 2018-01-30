
let origImage = UIImage(named: "imageNameMustBePng")

let tintedImage = origImage?.withRenderingMode(.alwaysTemplate)

btn.setImage(tintedImage, forState: .normal)

btn.tintColor = .redColor